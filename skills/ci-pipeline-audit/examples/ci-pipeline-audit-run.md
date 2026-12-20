# Worked example: a public repository's workflows

**User:** Can you audit our GitHub Actions? We got a Dependabot alert about some action being compromised and I realised nobody's looked at these since we set them up.

**Agent:** Reading `.dragon-buddy/config.json` — `practice.ci` is GitHub Actions, `project.deploy_target` is "Fly.io via GitHub Actions", `security.exposure` is `public`. `gh repo view` agrees: public, not a fork. So "anyone can trigger this" is literal here.

Two questions before I start. Report only, or should I apply fixes? And is anything in there deliberately unusual — a bot that opens PRs, a self-hosted runner?

**User:** Apply the safe stuff, propose anything bigger. The release workflow uses a GitHub App token to open the changelog PR, that's on purpose.

**Agent:** Inventory. `ls .github/workflows` shows five files; my table has five:

| Workflow | Triggers | Jobs | Runner |
| --- | --- | --- | --- |
| `ci.yml` | `pull_request`, `push: main` | test, lint | ubuntu-latest |
| `preview.yml` | `pull_request_target` | deploy-preview | ubuntu-latest |
| `triage.yml` | `issues: opened` | label | ubuntu-latest |
| `release.yml` | `push: tags v*` | build, publish | ubuntu-latest |
| `codeql.yml` | `push`, `schedule` | analyze | ubuntu-latest |

No local actions, no reusable workflows, `dependabot.yml` covers `npm` only.

Trust map — this is where the ranking comes from:

| Workflow | Triggered by | Reaches | Untrusted × privileged? |
| --- | --- | --- | --- |
| `ci.yml` | anyone (fork PR) | read token, no secrets | no |
| `preview.yml` | **anyone** (fork PR, no approval) | `FLY_API_TOKEN`, write token | **yes** |
| `triage.yml` | **anyone** (opening an issue) | write token (repo default) | **yes** |
| `release.yml` | maintainers (tag push) | `NPM_TOKEN`, `id-token: write`, App key | no |
| `codeql.yml` | collaborators, schedule | `security-events: write` | no |

Two rows pair an untrusted trigger with privileged reach. Those first.

---

### P1 — `preview.yml` runs the fork's code with the Fly token   **CRITICAL**

`.github/workflows/preview.yml:3-19`

```yaml
on: pull_request_target
...
      - uses: actions/checkout@v4
        with:
          ref: ${{ github.event.pull_request.head.sha }}
      - run: npm ci && npm run build
      - run: flyctl deploy --app pr-${{ github.event.number }}
        env:
          FLY_API_TOKEN: ${{ secrets.FLY_API_TOKEN }}
```

**Path:** fork the repo, add a `preinstall` script to `package.json`, open a PR. `pull_request_target` runs it without approval, checks out the fork's head, and `npm ci` runs the script. `FLY_API_TOKEN` is only set for the later deploy step, so the script does not see it directly — it does not need to. It writes a directory holding a fake `flyctl` to `$GITHUB_PATH`, and the deploy step runs that `flyctl` with the token in its environment. It can also read the write-scoped `GITHUB_TOKEN` from `.git/config`, because `persist-credentials` defaulted on. They leave with a token that deploys to your Fly organization.

**Fix — proposed, not applied** (it changes how previews work): split it. `preview-build.yml` on `pull_request` builds and uploads `dist/` as an artifact with no secrets. `preview-deploy.yml` on `workflow_run` downloads it into an empty directory and runs `flyctl deploy` against a fixed Dockerfile from the base branch that only `COPY`s `dist/`. The artifact is data; nothing from the fork executes in the job holding the token.

Until that lands, I'd disable `preview.yml`. That one I can do now if you want — it costs fork contributors their preview links for a few days.

**User:** Disable it. I'll do the split this week.

---

### P2 — `triage.yml` interpolates the issue title into shell   **HIGH**

`.github/workflows/triage.yml:14`

```yaml
      - run: |
          if echo "${{ github.event.issue.title }}" | grep -qi bug; then
            gh issue edit ${{ github.event.issue.number }} --add-label bug
          fi
```

**Path:** open an issue titled `"; gh api -X PATCH repos/$GITHUB_REPOSITORY -f default_branch=x; echo "`. The title becomes shell. The job has no `permissions:` block and `gh api repos/…/actions/permissions/workflow` reports `default_workflow_permissions: write`, so the token can push to any unprotected branch and edit releases.

**Fix — applied:**

```yaml
permissions:
  issues: write
...
      - env:
          TITLE: ${{ github.event.issue.title }}
          NUMBER: ${{ github.event.issue.number }}
        run: |
          if printf '%s' "$TITLE" | grep -qi bug; then
            gh issue edit "$NUMBER" --add-label bug
          fi
```

---

### Pattern sweep

Each pattern in `references/actions-attack-patterns.md`, per workflow. Abbreviated — the full grid is in the report:

- AI agent steps: none.
- Environment-file writes: none.
- Artifacts across trust boundaries: none today; the proposed `preview-deploy.yml` introduces one, and the proposal treats it as data.
- Caches: `release.yml` restores the npm cache with `actions/setup-node` `cache: npm`. `preview.yml` (pre-disable) saved into the same key in the base branch scope. **P3, MEDIUM** — a poisoned cache from a fork reaching the publish job. Resolved by P1's split, since `pull_request` jobs save into the PR's own scope; I've also set `cache: ''` on the publish job, because a release build should not need it.
- Token scope: no workflow had a `permissions:` block. Added `permissions: {}` at the top of all five, with per-job grants. **P4, MEDIUM.**
- `persist-credentials`: `false` added to every checkout except `release.yml`'s, which pushes the changelog commit.
- Lockfile at install: `ci.yml` and `release.yml` run `npm ci` — absent. `preview.yml` ran `npm ci` too, which did not help: frozen mode pins the versions, not the fork's own `package.json` scripts.
- What ships vs what was tested: `release.yml` rebuilds in its publish job rather than publishing the tarball its build job tested. **P5, LOW** — both jobs run from the same tagged commit with a frozen install, so the gap is a re-resolution window, not an attacker path today. Proposed: `npm pack` once, upload, publish that file. Release tags: any `v*` tag by anyone with push access fires it — added to the ruleset recommendation below.
- Renamed names: `gh api repos/<owner>/<repo>` on all 7 external owners; one, `jdoe/setup-fly-cache`, now answers as `flytools/setup-fly-cache`. Renamed, not released, so not critical — the reference now uses the current name, and the SHA is resolved from the new repository's tag.
- `secrets: inherit`, self-hosted runners, bot-identity checks: absent.
- OIDC: `release.yml` uses `id-token: write` for npm provenance only — no cloud role, nothing to check outside the repo.

`zizmor .` found 14 items. Eleven are the same as above. Two are `template-injection` on `${{ github.event.number }}` — a number, not attacker text; marked not applicable rather than "fixed". One is `excessive-permissions` on `codeql.yml`, now covered by P4.

### Pinning

31 `uses:` references: **0 pinned, 0 exempt, 31 unpinned.** Every SHA resolved with `git ls-remote --tags` against the upstream, the `^{}` commit taken where the tag is annotated — two were (`docker/build-push-action`, `superfly/flyctl-actions`). All 31 now carry SHA plus exact-version comment. After: **31 pinned, 0 exempt, 0 unpinned.**

Transitive: `superfly/flyctl-actions` is a Docker action whose `Dockerfile` starts `FROM alpine:latest`. The pin does not cover that image. It is in the (now disabled) preview job and in nothing else, so it goes away with the split — the proposal uses `flyctl` installed at a fixed version with its checksum instead.

`dependabot.yml` gained a `github-actions` entry, grouped, weekly, in the same commit as the pins. Without it, these 31 SHAs start going stale tonight.

Language dependencies: `package-lock.json` is committed; I have not audited manifest ranges or install scripts — that's `dependency-audit`, and the `preinstall` vector in P1 is a good reason to run it next.

### Settings

| Setting | Value |
| --- | --- |
| `default_workflow_permissions` | `write` → recommend `read` now that every workflow declares its own |
| `can_approve_pull_request_reviews` | `false` |
| `allowed_actions` | `all` |
| SHA pinning enforcement | available, off |
| Fork PR approval | first-time contributors |
| Environments | none; `FLY_API_TOKEN` and `NPM_TOKEN` are repository secrets |
| Branch rules | ruleset on `main`, requires review; **no rule on `v*` tags** — recommend one |

### Needs owner check

- **Scope of `FLY_API_TOKEN`.** The repository cannot show whether it is an org-wide token or one scoped to the preview apps, and that decides whether P1's blast radius is "preview apps" or "production". No severity on this line; P1 is critical either way. Check it in the Fly dashboard under the token's name.

### Deliberate exceptions

The release workflow's GitHub App token opens the changelog PR. That is why the App, not `GITHUB_TOKEN`, holds `pull-requests: write`. Kept; recorded with your reason. I did not flag it.

### Verification

`actionlint` clean on all five files. `ci.yml` and `codeql.yml` observed green on this branch's PR. `triage.yml` observed green after I opened and closed a test issue titled `bug: test "; echo injected; "` — labelled, nothing echoed. `release.yml` **not yet run**: it only fires on a tag, and I am not cutting one to test it. Its diff is pins and a `permissions:` block; check the first real release.

### Durable control

**Turn on SHA pinning enforcement for the repository.** It is the only control here that stops the next workflow from undoing step 4, and it is a setting rather than a file anyone can edit in a PR. Status: available, off. Running `zizmor` in CI on `.github/**` changes is the second, and I have not added it.

### Handed off

- `dependency-audit` — install scripts and manifest ranges, prompted by P1's vector.
- `secrets-and-config-audit` — nothing found in workflows or the last 50 build logs, so no handoff for credentials. Rotating `FLY_API_TOKEN` anyway is your call: `preview.yml` has been exploitable since it was added in March, and the repository is public.

---

## What this run got right

- **What the repository could not show was named, not guessed.** The token's scope went to the owner as one fact with the place to check it.
- **Severity came from the trust map.** Template injection on an issue title outranked 31 unpinned actions, because the issue workflow ran with a write token and the pins sat mostly in jobs that hold nothing. A pattern-ordered report would have led with pinning.
- **It asked before calling the App token a finding**, and recorded the answer instead of silently dropping the check.
- **Tool output was triaged, not pasted.** Two `zizmor` hits on a numeric field were marked not applicable, with the reason, rather than "fixed" to make the count look good.
- **The restructuring was proposed, the mechanical changes applied** — and the stop-gap (disable the workflow) was offered with its cost stated.
- **Pins and the update bot landed in the same change.** A pin with no update path is a pin to a version that will have a known bug.
- **The transitive image was found and named** rather than assumed covered by the action's SHA.
- **Verification was honest about the release workflow**: not run, why, and what to watch for.
- **Language dependencies were handed to `dependency-audit` by name**, with the reason it should be next.
