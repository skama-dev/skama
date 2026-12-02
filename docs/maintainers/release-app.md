# Release GitHub App

Releases are made by the `skama-release` GitHub App, owned by the `skama-dev` organisation. Using an app instead of the default workflow token lets the pull requests created by the release tooling trigger CI, and gives release tags an identity that does not depend on any maintainer.

## Configuration

| Setting | Value |
| --- | --- |
| Owner | `skama-dev` organisation, installable only on this account |
| Installed on | `skama-dev/skama` only |
| Webhook | Disabled |
| Contents | Read and write |
| Issues | Read and write |
| Pull requests | Read and write |
| Metadata | Read-only |

## Credentials

The app's private key is stored only as the `RELEASE_APP_PRIVATE_KEY` secret of the `release` environment, and its client ID as the `RELEASE_APP_CLIENT_ID` variable of the same environment. The `release` environment can only be used by workflows running on `main`.

Workflows exchange the private key for an installation token with `actions/create-github-app-token`. Installation tokens expire after one hour.

No copy of the private key is kept outside GitHub. To rotate it, generate a new key in the app settings, replace the secret, and delete the old key in the app settings.

## Release tags

The app is the only entry in the bypass list of the `release-tags` ruleset, so it is the only identity that can create release tags. See [branch-protection.md](branch-protection.md).

## Verify the configuration

Run `gh api orgs/skama-dev/installations --jq '.installations[] | {app_slug, repository_selection, permissions, events}'`. The `skama-release` installation must have `repository_selection` set to `selected`, the four permissions in the table above and no events.

Run `gh secret list --env release --repo skama-dev/skama` and `gh variable list --env release --repo skama-dev/skama`. They must list `RELEASE_APP_PRIVATE_KEY` and `RELEASE_APP_CLIENT_ID`.
