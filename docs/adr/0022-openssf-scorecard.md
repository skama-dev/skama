# ADR-0022: Assess the repository with OpenSSF Scorecard

- **Status:** Accepted
- **Date:** 2026-11-29

## Context

The repository has pinned actions, minimal workflow permissions, a ruleset on `main`, Dependabot, CodeQL and secret scanning (ADR-0016 to ADR-0021). These practices have only been checked by the maintainers, against their own criteria, and nothing warns if one of them degrades over time.

The alternatives considered were:

- The official OpenSSF Scorecard workflow, publishing the results to the Scorecard API.
- The same workflow without publishing, with the results only in the Security tab.
- Relying on the weekly scans run by the OpenSSF, which only cover popular projects.

## Decision

We will run the official OpenSSF Scorecard action in `.github/workflows/scorecard.yml`, weekly, on every push to `main` and whenever a branch protection rule changes. The results are published to the Scorecard API and uploaded to code scanning.

The workflow follows the restrictions required to publish results, so it only uses the approved actions and has no `run` steps.

## Consequences

- The security practices of the repository are assessed regularly by an independent tool, and regressions appear as code scanning alerts.
- Anyone can check the score before trusting the project, and the README can show a badge.
- Some checks cannot pass yet, such as `Maintained`, `Code-Review`, `Signed-Releases` and `Packaging`, so the first score is not representative.
- The Scorecard workflow cannot include custom steps while results are published.
