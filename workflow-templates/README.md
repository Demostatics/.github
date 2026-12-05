# Demostatics workflow templates

Org-wide GitHub Actions templates. In a repository: **Actions → New workflow → By Demostatics**, or copy the `.yml` files into `.github/workflows/` (replace `$default-branch` with the branch name, e.g. `master` in demostatics-web).

| Template | What it does |
|---|---|
| `pr-gate.yml` | Fails a pull request if a non-founder changes `.github/`, a commit has no `Signed-off-by`, or the author is not a founder and not in `.github/CONTRIBUTORS_SIGNED` on the base branch. |
| `claim.yml` | `/claim` on an open, unassigned issue assigns the commenter if they are a founder or listed in `CONTRIBUTORS_SIGNED`. Issues whose body says "Founder-only" are founders only. `/unclaim` removes yourself. |
| `secret-scan.yml` | Runs gitleaks (pinned version, SHA-256 checked) over the new commits of each pull request and default-branch push. |
| `post-merge-audit.yml` | On each default-branch push, flags commits that are not part of a merged pull request, or that change `.github/` without a founder, and opens an issue. |

## Setup in each repository

1. Repository variable `FOUNDERS` (Settings → Secrets and variables → Actions → Variables): `Fikoko,tezsezen`
2. `.github/CONTRIBUTORS_SIGNED`: one GitHub login per line, `#` starts a comment. Only founders edit it.
3. Copy the four workflows into `.github/workflows/`.

No secrets are used. All actions are pinned to full commit SHAs.
