# ADR-0025: Make releases with an organisation GitHub App

- **Status:** Accepted
- **Date:** 2026-12-01

## Context

The release tooling must open release pull requests and create release tags. Resources created with the default `GITHUB_TOKEN` do not trigger workflows, so its release pull requests would have no CI and could never satisfy the `main` ruleset (ADR-0019). The `release-tags` ruleset (ADR-0024) blocks tag creation for everyone, so a single identity has to be allowed to bypass it.

The alternatives considered were:

- A GitHub App owned by the organisation, with minimal permissions and its private key in a protected environment.
- A fine-grained personal access token, tied to a maintainer's account, renewed by hand, and attributing its actions to that maintainer.
- The default `GITHUB_TOKEN`, whose release pull requests would not trigger CI.

## Decision

We will create the `skama-release` GitHub App in the `skama-dev` organisation, installed only on `skama-dev/skama`, with no webhook and with read and write access to contents, issues and pull requests.

Its private key is stored only as a secret of the `release` environment, which can only be used by workflows running on `main`, and its client ID as a variable of the same environment. Workflows obtain one-hour installation tokens with `actions/create-github-app-token`.

The app is the only entry in the bypass list of the `release-tags` ruleset.

The configuration is documented in `docs/maintainers/release-app.md`.

## Consequences

- Release pull requests trigger CI and go through the `main` ruleset like any other pull request.
- Only the release process can create release tags, under an identity that does not depend on any maintainer.
- Tokens are short-lived and limited to one repository and three permissions.
- Workflows on other branches cannot read the private key.
- The private key has to be rotated by generating a new one in the app settings.
