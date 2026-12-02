# ADR-0026: Automate releases with release-please

- **Status:** Accepted
- **Date:** 2026-12-02

## Context

Pull request titles follow Conventional Commits (ADR-0023), release tags are protected (ADR-0024) and the `skama-release` GitHub App can create them (ADR-0025). Computing the next version, updating it in several files, writing release notes and creating the tag are still manual tasks.

The alternatives considered were:

- release-please, which opens a release pull request that is reviewed and merged like any other.
- python-semantic-release, which releases directly on merge, with no review step before the tag is created.
- Changesets, which requires a change file in every pull request and targets npm monorepos.

## Decision

We will use release-please with the `python` release type, run by a `Release` workflow on every push to `main` with an installation token of the `skama-release` app.

- Tags have the form `vX.Y.Z`, without a component name (ADR-0007).
- Before 1.0, breaking changes bump the minor version.
- Release pull requests are titled `chore: release X.Y.Z`, which passes the `PR title` check, and are kept up to date with `main`.
- The version of the `skama` package in `uv.lock` is updated together with `pyproject.toml`, so that `uv sync --locked` keeps passing.
- Pull requests opened by `skama-release[bot]` are exempt from the `DCO` check, like those opened by Dependabot.

The process is documented in `docs/maintainers/releasing.md`.

## Consequences

- Versions and release notes are derived from the commit history, so pull request titles directly shape each release.
- Every release goes through a reviewed pull request and the required checks before its tag is created.
- Only `feat`, `fix`, `perf`, `revert` and breaking changes trigger a release.
- Each run of the workflow creates a deployment record in the `release` environment.
- Publishing the packages from the release tag is decided in a later ADR.
