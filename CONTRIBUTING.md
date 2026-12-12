# Contributing to Demostatics

Thanks for helping. These rules apply to every Demostatics repository. A repository can add its own `CONTRIBUTING.md` for setup and style; the rules below still apply, because the org checks enforce them on every pull request.

## Before you start: get on the list

Only founders and signed contributors can open pull requests and claim issues.

- Founders are listed in [`.github/FOUNDERS`](https://github.com/Demostatics/.github/blob/main/.github/FOUNDERS).
- Contributors are listed in [`.github/CONTRIBUTORS_SIGNED`](https://github.com/Demostatics/.github/blob/main/.github/CONTRIBUTORS_SIGNED).

If you are not on either list, ask a founder to add you (email [admin@demostatics.com](mailto:admin@demostatics.com)). A pull request from anyone else fails the PR gate. Please do not open a pull request to add yourself: both lists are under `.github/`, which only founders change.

## Pick an issue with `/claim`

1. Find an open issue that nobody is assigned to.
2. Comment `/claim` on it. The bot assigns it to you, or replies with the reason it could not.
3. If you stop working on it, comment `/unclaim` so someone else can take it.

Issues marked **Founder-only** can only be claimed by founders. Only one person holds an issue at a time; if it is already assigned, talk to that person in the issue first.

## Make your change

- Work on a branch, not on the default branch. Every change reaches the default branch through a pull request.
- Keep a pull request to one issue or one change.
- **Sign off every commit** with `git commit -s`. This adds a line like

  ```
  Signed-off-by: Your Name <you@example.com>
  ```

  By signing off you certify the [Developer Certificate of Origin](https://developercertificate.org/): you wrote the change, or otherwise have the right to submit it under the repository's license. Any commit without a `Signed-off-by` line fails the PR gate.

  Forgot? Fix the last commit with `git commit --amend -s --no-edit`, or every commit on your branch with `git rebase --signoff <base-branch>`, then `git push --force-with-lease`.

- **Do not change files under `.github/`** (workflows, templates, the founder and contributor lists). These are founder-only in every repository, and the PR gate fails a pull request from anyone else that touches them. If something there needs to change, open an issue.
- **Never commit secrets**: passwords, API keys, tokens, private keys, `.env` files. Every pull request and every push to the default branch is scanned with gitleaks, and a finding fails the check. If you did commit a secret, deleting it in a later commit is not enough, because it stays in history. Tell a founder right away so it can be revoked; see [SECURITY.md](https://github.com/Demostatics/.github/blob/main/SECURITY.md).

## Open the pull request

- Fill in the pull request template, and link the issue you claimed (`Closes #123`).
- The checks that run:

  | Check | Fails when |
  |---|---|
  | PR gate | a commit has no `Signed-off-by`, you are not a founder or signed contributor, or a non-founder changed `.github/` |
  | Secret scan | gitleaks finds a secret in your new commits |

  The gate always runs the version on the default branch, so a pull request cannot change its own checks.

- A founder reviews and merges. Do not merge your own pull request unless a founder has approved it: after every push to the default branch, an audit opens an issue for any pull request that was merged without a founder's merge or approval, and for any commit that did not come through a merged pull request.

## Conduct and security

- Everyone in the project follows the [Code of Conduct](https://github.com/Demostatics/.github/blob/main/CODE_OF_CONDUCT.md).
- Report vulnerabilities privately, as described in [SECURITY.md](https://github.com/Demostatics/.github/blob/main/SECURITY.md), never in a public issue.

## Questions

Open a discussion or an issue in the repository you are working on, or email [admin@demostatics.com](mailto:admin@demostatics.com).
