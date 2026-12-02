# Releasing

Releases are automated with [release-please](https://github.com/googleapis/release-please), configured in `release-please-config.json` and `.release-please-manifest.json`, and run by the `Release` workflow on every push to `main`.

## How a release is made

1. Pull requests are merged into `main` with Conventional Commits titles.
2. When `main` has commits of type `feat`, `fix`, `perf` or `revert`, or a breaking change, the `skama-release` app opens a release pull request titled `chore: release X.Y.Z`. The pull request is kept up to date as more commits reach `main`.
3. The release pull request updates the version in `pyproject.toml`, `uv.lock` and `.release-please-manifest.json`, and adds the release notes to `CHANGELOG.md`.
4. A maintainer reviews it and merges it like any other pull request, once every required check has passed.
5. On that merge, the app creates the `vX.Y.Z` tag and the GitHub release.

Commits of type `docs`, `ci`, `chore`, `test`, `refactor`, `build` and `style` are included in the next release but do not trigger one on their own.

## Version numbers before 1.0

- A `fix` bumps the patch version, for example from `0.1.0` to `0.1.1`.
- A `feat` bumps the minor version, for example from `0.1.0` to `0.2.0`.
- A breaking change also bumps the minor version, not the major one, until `1.0.0`.

## Identity and permissions

The workflow uses an installation token of the `skama-release` app, so the release pull request triggers CI and the app can create the tag despite the `release-tags` ruleset. See [release-app.md](release-app.md) and [branch-protection.md](branch-protection.md).

Release pull requests are exempt from the `DCO` check, because their commits are created by the app.

## Publishing

Publishing the packages to PyPI and npm from the release tag is not set up yet.
