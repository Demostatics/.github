# Demostatics org checks

Every Demostatics repository has one file, `.github/workflows/org-checks.yml`, that calls the reusable workflows in this repository (`.github/workflows/`). Change a rule here once and every repository picks it up.

| Check | When | What it does |
|---|---|---|
| PR gate | pull request | Fails if a non-founder changes `.github/`, a commit has no `Signed-off-by`, or the author is not a founder and not in `CONTRIBUTORS_SIGNED`. |
| Secret scan | pull request, push to default branch | gitleaks (pinned, SHA-256 checked, built-in rules only) over the new commits. |
| Post-merge audit | push to default branch | Flags commits not part of a merged pull request, and `.github/` changes not landed by a founder; opens an issue. |
| Claim | issue comment | `/claim` assigns an open, unassigned issue to a founder or signed contributor; "Founder-only" issues stay with founders. `/unclaim` removes yourself. |

## Lists (only founders edit them)

- `.github/FOUNDERS`: founders.
- `.github/CONTRIBUTORS_SIGNED`: contributors (committers) who may open pull requests and claim issues.

One GitHub login per line; `#` starts a comment. Both are public because this repository is public.

## Adding a new repository

Copy `workflow-templates/org-checks.yml` to `.github/workflows/org-checks.yml` and set the push branch to the repository's default branch (or pick **Demostatics org checks** under Actions → New workflow). Nothing else is needed: no variables, no secrets.

## Contributing

Sign off every commit (`git commit -s`). Files under `.github/` are founder-only in every repository.

## Community files

`CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, the issue forms in `.github/ISSUE_TEMPLATE/` and `.github/pull_request_template.md` in this repository are the defaults for every Demostatics repository that has no file of its own with the same name. The issue forms have a "Who can claim this" field; choosing "Founder-only" puts that word in the issue body, which is what `/claim` checks.
