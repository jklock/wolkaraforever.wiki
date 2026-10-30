# Releases

Bind a release or candidate claim to one exact SHA. Inspect the actual failing CI job before changing tags or retrying another release lane. The experimental IPA scope is limited to the documented project code and does not include game data, signing material, or exported macOS content.

Follow the canonical release and rollback policy for tagging, release notes, and evidence.

## Release checklist

1. Start from a clean tree and identify the exact candidate SHA.
2. Run the required source, documentation, simulator, and device checks for the claimed scope.
3. Investigate a failing action from its real job output; do not retag around uncertainty.
4. Write release notes from the committed changes and distinguish verified behavior from remaining gaps.
5. Publish only the artifact documented for that execution mode. Never include game data, account data, signing material, or device exports.

Rollback follows the canonical release process and is itself an evidence-bearing operation.

**Source of truth:** [repository workflow](https://github.com/jklock/wolkaraforever/blob/main/development/guides/REPOSITORY_WORKFLOW.md) and [release workflow](https://github.com/jklock/wolkaraforever/blob/main/.github/workflows/release.yml)
**Last reviewed:** 2026-10-30
