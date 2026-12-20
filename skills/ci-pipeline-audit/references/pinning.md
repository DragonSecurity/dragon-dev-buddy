# Pinning and settings

How to pin what a pipeline fetches so that it cannot change under you, how to keep those pins current, and how to read the settings that decide what a workflow may do. Step 4 and step 5 of the skill.

## What a pin is

A tag (`@v4`, `@v4.2.2`) and a branch (`@main`) are pointers the action's owner, or whoever compromises them, can move. A full 40-character commit SHA cannot be moved. A short SHA can be: GitHub rejects short SHAs in `uses:` for that reason, and a collision is cheap to manufacture.

The form to write:

```yaml
- uses: actions/checkout@11bd71901bbe5b1630ceea73d27597364c9af683 # v4.2.2
```

The trailing comment is what update bots read to tell you a newer version exists, and what a reviewer reads to know what the SHA is meant to be. Use the exact version (`# v4.2.2`), not the major (`# v4`).

`actions/*` and `github/*` are pinned too. The threat is a tag moving, and first-party tags move every release by design.

## Resolving a tag to a SHA

Resolve it yourself from the upstream repository. Do not copy a SHA from a blog post, an issue or another repository's workflow — that is trusting someone else's pin.

```sh
# Lists the upstream's tags. For an annotated tag, the line ending in ^{} is the commit.
git ls-remote --tags https://github.com/actions/checkout 'v4.2.2*'
```

The trap: an annotated tag has its own object SHA, distinct from the commit it points at. `gh api repos/O/R/git/ref/tags/v4.2.2` returns the **tag object** for an annotated tag (`"type": "tag"`), and pinning that SHA fails or resolves to something unintended. Take the `^{}` line from `ls-remote`, or the commit from:

```sh
gh api repos/actions/checkout/commits/v4.2.2 --jq .sha
```

Tools that do this across every workflow: `pinact` and `ratchet`. Installing either is itself a supply-chain choice — pin the tool's version.

## Impostor commits

Forks share an object network with their parent. A commit that exists only in someone's fork of `actions/checkout` can be referenced as `actions/checkout@<that-sha>`, and GitHub will run it. `gh api repos/O/R/commits/<sha>` succeeds for such a commit too, so a successful lookup proves nothing.

The check is reachability from the upstream's own refs: the SHA must appear in `git ls-remote` output for the upstream (as a tag's `^{}` line or a branch head). Pinning only to tagged releases makes this check one `grep`. `zizmor` checks for impostor commits among its online audits, which run when it is given a GitHub token.

A pin that matches no upstream tag is a finding until someone explains where it came from.

## Transitive pins

A SHA pin freezes the action's own files. It does not freeze what those files fetch:

- A **composite action** whose `action.yml` says `uses: other/thing@v1` still runs whatever `v1` points at today.
- A **Docker action** whose `action.yml` says `image: docker://some/image:latest`, or whose `Dockerfile` starts `FROM some/image:3`, pulls a moving image.
- A **JavaScript action** is self-contained once its `dist/` is committed, which is why the pin covers it fully.

Read the pinned version's `action.yml` to find out which one you have:

```sh
gh api "repos/O/R/contents/action.yml?ref=<sha>" --jq .content | base64 --decode
```

You cannot fix a third party's transitive pins from your repository. Report them as residual risk, and prefer an alternative action — or a `run:` step — where the residue sits in a privileged job.

## Images and downloaded tools

- `docker://image:tag`, `container: image:tag` and `services: … image: tag` all pin by digest: `image@sha256:<digest>`. Use the multi-arch index digest, from `docker buildx imagetools inspect image:tag` or `crane digest image:tag`.
- `curl -sSfL https://… | sh` runs whatever the URL serves today. Download a fixed version and check it against a checksum that does **not** come from the same place: one committed in the repository beside the pinned version, or a signature verified against a key or signer identity you pinned. A `.sha256` fetched from the same release page in the same step proves only that the download finished — whoever can replace the binary can replace its checksum.
- Setup actions (`setup-node`, `setup-go`, `setup-python`) with `version: latest` or `lts/*` are a moving toolchain. A version file in the repository (`.nvmrc`, `go.mod`, `.python-version`) is a pin the update bot can move.

## Keeping pins current

A pin nobody updates is a pin to a version with known bugs. Pinning is only half the change; the update bot is the other half, and it belongs in the same pull request.

Dependabot reads SHA pins with a version comment and updates both:

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directories:
      - /
      - /.github/actions/*   # local composite actions are not scanned without this
    schedule:
      interval: weekly
    groups:
      actions:
        patterns: ["*"]
```

Renovate: the `helpers:pinGitHubActionDigests` preset pins and updates actions, and `docker:pinDigests` does the same for images. Check whether the organization already publishes a shared Renovate preset before writing a local one — a second, divergent configuration is how half the repositories stop being updated.

## Settings the files cannot show

Read these with `gh api`. A `404` or `403` usually means the token lacks admin on the repository or organization; report the setting as unreadable rather than guessing.

```sh
R=OWNER/REPO

# Whether Actions runs, and which actions are allowed: all, local_only or selected.
# Where GitHub exposes it, this also reports whether full-SHA pins are enforced.
gh api repos/$R/actions/permissions
gh api repos/$R/actions/permissions/selected-actions

# Default GITHUB_TOKEN scope (read or write), and whether Actions may create and approve PRs.
gh api repos/$R/actions/permissions/workflow

# Approval required before fork PR workflows run: first-time contributors, or all outside collaborators.
gh api repos/$R/actions/permissions/fork-pr-contributor-approval

# Environments and their protection rules: required reviewers, wait timers, branch policies.
gh api repos/$R/environments --jq '.environments[] | {name, protection_rules}'

# Branch rules on what deploys.
gh api repos/$R/rulesets
gh api repos/$R/branches/main/protection

# Organization defaults, which repositories inherit unless they override.
gh api orgs/ORG/actions/permissions
gh api orgs/ORG/actions/permissions/workflow
gh api orgs/ORG/actions/runner-groups --jq '.runner_groups[] | {name, visibility, allows_public_repositories}'
```

What to look for:

| Setting | Finding when |
| --- | --- |
| `default_workflow_permissions` | `write`, and workflows lack their own `permissions:` blocks |
| `can_approve_pull_request_reviews` | `true` where a required review is the control on what merges — unless a release bot needs it and that was decided deliberately |
| `allowed_actions` | `all` on a repository holding deploy or publish credentials |
| SHA pinning enforcement | available and off — this is the durable control for step 4 |
| Fork PR approval | first-time contributors only, on a public repository with self-hosted runners or expensive jobs |
| Environment protection | a deploy environment with no required reviewers, or none at all and deploy secrets at repository level |
| Runner groups | a group with `allows_public_repositories: true` containing persistent runners |
