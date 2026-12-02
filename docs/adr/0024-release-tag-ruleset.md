# ADR-0024: Protect release tags with a ruleset

- **Status:** Accepted
- **Date:** 2026-11-30

## Context

Release tags in the form `vX.Y.Z` (ADR-0007) will trigger the publication of both packages. Anyone with write access can currently create, move or delete such a tag. A tag created by mistake would publish an unwanted version, and a moved tag would no longer match the published code. Published versions cannot be reused (ADR-0012), so these mistakes cannot be undone.

The alternatives considered were:

- A ruleset for `v*` that restricts creations, updates and deletions, with only the release GitHub App in the bypass list.
- The same ruleset with the maintainers in the bypass list, to allow manual releases.
- No protection for tags.

## Decision

We will protect every tag matching `v*` with a repository ruleset named `release-tags`, which restricts creations, updates and deletions. Its bypass list is empty until the GitHub App used by the release tooling is created, and will then contain only that app.

The configuration is documented in `docs/maintainers/branch-protection.md`.

## Consequences

- Release tags can only be created by the release process, so every published version comes from it.
- A release tag always points to the commit it was created on.
- There is no manual release path, so a failure in the release process has to be fixed in the process itself.
- No release tag can be created until the release GitHub App is added to the bypass list.
