# ADR-0023: Check pull request titles and sign-offs in CI

- **Status:** Accepted
- **Date:** 2026-11-29

## Context

Pull requests are merged with squash, so their titles become the commit messages on `main`, which the release tooling will use to compute versions and release notes. `CONTRIBUTING.md` requires Conventional Commits titles and a Developer Certificate of Origin sign-off on every commit, but neither requirement is checked.

Dependabot commits carry no sign-off (ADR-0020), and editing a pull request title does not trigger the default `pull_request` events.

The alternatives considered were:

- A job that validates the title with a regular expression, or a third-party action such as `amannn/action-semantic-pull-request`, usually run on `pull_request_target`.
- A job that checks the sign-off of every commit, or the DCO GitHub App, an external app with access to the organisation.

## Decision

We will add a `Pull request` workflow, triggered when a pull request is opened, edited, reopened or updated, with two jobs.

- `PR title` validates the title against the types and scopes listed in `CONTRIBUTING.md`, receiving the title through an environment variable.
- `DCO` checks that every non-merge commit in the pull request has a `Signed-off-by` line matching its author. It is skipped for pull requests opened by Dependabot, identified by the user who opened the pull request.

Both checks are required by the `main` ruleset (ADR-0019), together with `CI result`.

## Consequences

- Every commit on `main` has a Conventional Commits message that the release tooling can rely on.
- Every human contribution carries a DCO sign-off.
- Editing a pull request title runs only these two checks, not the full CI.
- Adding a type or scope requires updating the workflow and `CONTRIBUTING.md` together.
- Commits pushed by other people to a Dependabot pull request are not checked for a sign-off.
