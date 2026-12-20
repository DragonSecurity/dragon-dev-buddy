---
name: ci-pipeline-audit
description: Audits CI/CD pipelines, GitHub Actions above all, for the ways a pipeline is turned against its own repository — actions and images pinned by mutable tag, untrusted input interpolated into shell, pull_request_target and workflow_run handing a stranger's code the secrets, token permissions wider than the job, self-hosted runners reachable from forks, AI agents reading a stranger's text with write access. Use when someone says "audit our github actions", "are my workflows safe", "pin our actions", "pin actions to SHA", "check our CI security", "review this workflow", "is pull_request_target safe here", "lock down GITHUB_TOKEN permissions", "is our AI review workflow safe", "zizmor says", or after a compromised-action advisory. A workflow is production code that strangers can trigger, running next to your deploy credentials.
---

# CI Pipeline Audit

A pipeline is the most privileged code a repository owns and the least reviewed. It holds the deploy credentials, the package-publishing token and a write-scoped `GITHUB_TOKEN`, and a public repository lets anyone on the internet start it by opening a pull request, filing an issue or leaving a comment. Most workflows were copied from a README, work on the first try, and are never read again.

The audit has one question underneath every check: **who can make this run, and what can it reach when it does?** A tag-pinned action in a workflow with no secrets and a read-only token is hygiene. The same action in a release job holding an npm token is a supply-chain path. Rank by the pairing, never by the pattern alone.

Security angle: this is where supply-chain attacks land. When the `tj-actions/changed-files` tags were retargeted in March 2025, every workflow that referenced a tag ran the attacker's commit and printed its secrets to the build log; every workflow pinned to a commit SHA ran the code it had always run.

## First-run check

Read `.dragon-buddy/config.json`. If missing, run `buddy-setup` first. Pull: `project.name`, `project.deploy_target`, `security.exposure`, `practice.ci`, `output.reports_dir`, `skill_level`.

`security.exposure` and the repository's actual visibility decide the threat. Read visibility with `gh repo view --json visibility,isFork` rather than trusting the config: a public repository is the case where "anyone can trigger this" is literal.

If `practice.ci` is not GitHub Actions, the Workflow still applies — triggers, trust, pinning and token scope exist on every CI system — but `references/actions-attack-patterns.md` is written against Actions syntax. Say so, and translate rather than skip.

## Inputs

Ask only for what you cannot read:
- **Scope.** Every workflow in the repository, one workflow, or a pull request that changes workflows. A PR touching `.github/` is reviewed in full context: what the changed workflow can reach after the change, not only the lines in the diff.
- **Audit or apply.** Report only, or make the changes. Pinning and permission changes are mechanical and usually wanted; trigger restructuring changes how a team works and is proposed, not done.
- **Deliberate exceptions.** A setting that looks wrong may be a decision — Actions allowed to open pull requests so a release bot can work, a self-hosted runner for hardware access. Ask before calling a deliberate trade-off a finding, and record it either way.

## Workflow

1. **Inventory everything that runs.** List every file under `.github/workflows/` (both `.yml` and `.yaml`), every local action under `.github/actions/` or any other `action.yml` in the tree, every reusable workflow called by `uses:` at job level, and the update config (`.github/dependabot.yml`, `renovate.json` or its variants). For each workflow record its triggers, its jobs and its runner labels. Done when the count of workflows in your table equals the count on disk.

2. **Map trust: trigger to reach.** For every workflow, write one row: who can trigger it (anyone, any account that can fork, collaborators only, schedule or dispatch only), and what it can reach (each secret it names, its effective `GITHUB_TOKEN` scopes, `id-token: write`, environments, self-hosted runners). The pairs to find are **untrusted trigger plus privileged reach**: `pull_request_target`, `workflow_run`, `issue_comment`, `issues` and `discussion` events on a public repository, in a job that also holds a secret or a write scope. Done when every workflow has a row and every such pairing is named — those rows are audited first in step 3.

3. **Check the exploitable patterns, worst first.** Work `references/actions-attack-patterns.md` across every workflow, in its order: untrusted code checked out under a privileged trigger; `${{ }}` expressions carrying attacker-controlled text into `run:` or `actions/github-script`; AI agent steps that read a stranger's text with tools or secrets in reach; writes of untrusted data to `$GITHUB_ENV`, `$GITHUB_PATH` or `$GITHUB_OUTPUT`; artifact and cache poisoning across a trust boundary; installs that do not enforce the lockfile; a release that ships something other than what was tested; references to renamed or released names; token scope; `persist-credentials`; `secrets: inherit`; self-hosted runners; OIDC trust policies; bot-identity checks. Run `zizmor` and `actionlint` if they are installed, and triage their output against the trust map rather than pasting it — a tool flags patterns, and severity lives in step 2. A pattern that is only a missing best practice — no `permissions:` block, an unpinned action — in a workflow no untrusted actor can reach is hardening, and is reported as hardening. Done when each pattern is marked found, absent, not applicable or **needs owner check** for each workflow; a pattern left unmarked was not checked.

4. **Pin everything that is fetched at run time.** Every third-party and first-party `uses:` reference on a full 40-character commit SHA with the version as a trailing comment; every `docker://` reference, `container:` and `services:` image by digest; every installer that downloads a tool (`curl … | sh`, a setup action with `version: latest`) at a fixed version with a checksum where one is published. Local `./` actions are exempt from pinning and not from step 3. Resolve each SHA from the upstream tag yourself, and check it is reachable from that upstream rather than only from a fork in its network. `references/pinning.md` has the resolution commands, the annotated-tag trap, transitive pins inside composite and Docker actions, and the update-bot configuration that keeps pins from rotting. Done when every `uses:` line is counted as pinned, exempt or a finding, and the three counts add up to the total.

   Language dependency pinning — lockfiles, version ranges, install scripts — belongs to `dependency-audit`. Hand it over by name rather than auditing manifests here at half depth.

5. **Read the settings the files cannot show.** Default workflow token permissions, whether Actions can create and approve pull requests, which actions are allowed to run at all and whether full-SHA pins are enforced, the approval rule for fork pull requests from outside contributors, environment protection rules and their required reviewers, and branch rules on the branches that deploy. The `gh api` calls are in `references/pinning.md`. Done when each setting is stated as read from the API, or as **needs owner check** — no severity, the exact fact and where the owner can see it. Never inferred from the YAML, and never assumed from a platform default in either direction.

6. **Apply, if asked, smallest blast radius first.** Pins and a top-level `permissions:` block with per-job grants first, because they cannot change what a workflow does when it is used as intended. Moving `${{ }}` expressions into `env:` and quoting them next. Splitting a privileged trigger into an unprivileged build plus a privileged `workflow_run` consumer last, as a proposal with the design written out, because it changes the team's process. Run `actionlint` after every edit. Done when `actionlint` is clean and each changed workflow is stated as **observed running green** after the change or as **not yet run** — a workflow edit that has never executed is unverified, not fixed.

7. **Leave a durable control.** An audit is a snapshot; the next copied-from-a-README workflow undoes it. Name the one control that keeps the findings fixed — `zizmor` running in CI on changes under `.github/`, the org policy requiring SHA pins, the update bot configured for the `github-actions` ecosystem — and say whether it is in place. Done when exactly one control is named as the next change, with its status.

## Output format

```markdown
# CI pipeline audit: [project]
[date] · [n] workflows · [n] `uses:` refs ([n] pinned, [n] exempt, [n] unpinned) · visibility: [public/private/internal]

## Trust map
| Workflow | Triggered by | Reaches | Untrusted × privileged? |
| --- | --- | --- | --- |

## Findings
### P1 — [title]   **[CRITICAL | HIGH | MEDIUM | LOW]**
`.github/workflows/file.yml:line` · trigger: [event] · reach: [secrets / scopes]
**Path:** [who does what, step by step, and what they leave with]
**Fix:** [the change, as YAML where it fits]

## Pinning
[counts; each unpinned ref with file:line; transitive pins not covered]

## Settings
[each setting: value read from the API, or "needs owner check"]

## Needs owner check
[each fact the repository cannot show — cloud trust policy, runner isolation, an unreadable setting — what it decides, and where the owner can see it. No severity.]

## Deliberate exceptions
[what looked wrong, who decided it, and why it stays]

## Durable control
[the one next change, and whether it exists]

## Handed off
[to `dependency-audit` / `secrets-and-config-audit` — what and why]
```

## Buddy (optional, when the MCP server is connected)

**Advise first.** Before you begin — and at any handoff to another skill — call `buddy_advise` with a one-line description of the *task* (the work, not a skill name). Load whatever it ranks highest if you have not already committed to a skill. It is advisory, never blocking: if the registered server has no `buddy_advise` (an older buddy, or the Fable build), route by hand via `buddy-setup`'s `references/setup-routing.md` and carry on. The `skills_used` you pass to `buddy_observe` below is exactly what trains that ranking, so always pass it.

Close the run by calling `buddy_observe`:
- `summary`: `"Audited <n> CI workflows: <n> untrusted-trigger paths to secrets, <n>/<n> action refs pinned, worst is <one clause>."`
- `kind`: `config`
- `skills_used`: `["dragon-dev-buddy:ci-pipeline-audit"]`

Relay the reaction verbatim.

## File output

One report in `output.reports_dir` as `YYYY-MM-DD-ci-pipeline-audit.md`. Applied fixes go into the workflow files as their own commits — pins in one, permissions in another, trigger restructuring separately — so a reviewer can tell a mechanical change from a behavioral one.

If a secret value turns up in a workflow file or a build log, stop and hand it to `secrets-and-config-audit`: a live credential is rotated before it is reported, and the report records its location and first four characters, never the value.

## Reference library

Load these for depth when the task calls for it:
- `references/actions-attack-patterns.md`: the four verdicts, then each exploitable pattern in step 3's order — what it looks like in YAML, who can trigger it, the exploit path, and the fix — and the list of attacker-controlled expression contexts.
- `references/pinning.md`: resolving a tag to a commit SHA safely, impostor commits, checksums that prove something, transitive pins in composite and Docker actions, keeping pins current with Dependabot or Renovate, and the `gh api` calls for the repository and organization settings in step 5.

## Worked example

See `examples/ci-pipeline-audit-run.md` for an audit of a public repository whose PR-preview workflow handed a fork's code the deploy token, with the pinning pass and the one exception that was kept on purpose. Treat it as the quality target, not a script to copy verbatim.

## Quality bar

- Every workflow file on disk appeared in the inventory, and the count was checked against the directory.
- Every workflow had a trust-map row, and every untrusted-trigger-plus-privileged-reach pairing was named and audited first.
- Every pattern in the attack-patterns reference was marked found, absent or not applicable per workflow.
- Severity came from the trust map — the same pattern was ranked differently in a workflow with secrets than in one without.
- Pinned, exempt and unpinned `uses:` counts added up to the total, and each SHA applied was resolved from the upstream tag rather than copied from somewhere else.
- Repository and organization settings were read from the API or listed as needs owner check, with no severity and the exact fact named — never inferred from YAML or assumed from a platform default.
- A missing best practice in a workflow no untrusted actor reaches was reported as hardening, not as a vulnerability.
- Deliberate exceptions were asked about and recorded with their reason, not reported as findings.
- Applied changes passed `actionlint`, and each changed workflow was stated as observed running or not yet run.
- Language dependency pinning was handed to `dependency-audit`, and any credential found was handed to `secrets-and-config-audit` before anything else was reported.
- Exactly one durable control was named as the next change.
