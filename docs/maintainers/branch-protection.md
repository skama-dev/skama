# Branch and tag protection

The `main` branch and the release tags are protected by repository rulesets, configured in Settings > Rules > Rulesets. The `main` ruleset has an empty bypass list, so its rules also apply to maintainers. The `release-tags` ruleset can only be bypassed by the release GitHub App.

## The main branch

The `main` ruleset applies to the default branch.

| Rule | Setting |
| --- | --- |
| Restrict deletions | Enabled |
| Block force pushes | Enabled |
| Require linear history | Enabled |
| Require signed commits | Enabled |
| Require a pull request before merging | No required approvals, conversation resolution required, squash as the only merge method |
| Require status checks to pass | `CI result`, `PR title` and `DCO` from GitHub Actions, branches must be up to date |

### Why there are no required approvals

The project has a single maintainer, and GitHub does not allow authors to approve their own pull requests. Required approvals and code owner reviews will be enabled when a second maintainer joins.

## Release tags

The `release-tags` ruleset applies to every tag matching `v*`.

| Rule | Setting |
| --- | --- |
| Restrict creations | Enabled |
| Restrict updates | Enabled |
| Restrict deletions | Enabled |
| Block force pushes | Enabled |
| Bypass list | The `skama-release` GitHub App, always allowed |

Release tags trigger the publication of the packages, and published versions cannot be reused. Nobody can create, move or delete a release tag by hand. Only the `skama-release` app, used by the release tooling, can create them. See [release-app.md](release-app.md).

## Verify the configuration

Run `gh api repos/skama-dev/skama/rules/branches/main --jq '.[].type'`. The output must list `deletion`, `non_fast_forward`, `required_linear_history`, `required_signatures`, `pull_request` and `required_status_checks`, in any order.

Run `gh api repos/skama-dev/skama/rules/branches/main --jq '.[] | select(.type == "required_status_checks") | .parameters.required_status_checks[].context'`. The output must list `CI result`, `PR title` and `DCO`.

Run `gh api repos/skama-dev/skama/rulesets --jq '.[] | {name, target, enforcement}'`. The output must list the `main` ruleset with target `branch` and the `release-tags` ruleset with target `tag`, both `active`.
