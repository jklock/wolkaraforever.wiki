# Contributing

Use a short-lived, single-purpose branch and a reviewed pull request. Keep product behavior, upstream ingestion, documentation-only work, and formatting cleanup separate. Run the narrowest relevant checks and record exact-SHA evidence for claims beyond source behavior.

Platform, security, device tooling, release automation, and repository policy require maintainer review. Start with [[Repository Workflow]] and [[Architecture and Layering]].

## Before opening a pull request

1. Rebase on current `main`; do not force-push a shared branch.
2. Keep the diff focused and add the narrowest owning test when behavior changes.
3. Update canonical documentation when commands, architecture, setup, or behavior changes.
4. Run the relevant layer gate, documentation gate, and focused suite; state explicitly what was not run.
5. Classify evidence accurately: source, simulator, installed app, and human gameplay are different claims.

**Source of truth:** [CONTRIBUTING.md](https://github.com/jklock/wolkaraforever/blob/main/CONTRIBUTING.md) and [repository workflow](https://github.com/jklock/wolkaraforever/blob/main/development/guides/REPOSITORY_WORKFLOW.md)
**Last reviewed:** 2026-10-30
