# Repository Workflow

Work from current `main`, use pull requests, resolve conversations, and run the required checks before merge. Protect the layer boundary: do not hand-edit `platform/`; use patches and overlays for WolkaraForever behavior.

The ruleset, code ownership, review, merge, CI, release, and evidence policies are maintained in the repository—not in this summary.

## Merge discipline

Use a pull request with the required approval, resolved conversations, CODEOWNERS review where applicable, stale-review dismissal, and linear history. Squash ordinary focused pull requests. Reserve merge commits for an intentional integration branch. Do not mix product changes, documentation-only maintenance, and upstream ingestion in one pull request.

Before a release claim, bind the evidence to the exact candidate SHA and inspect the actual failing action before changing tags or trying another lane.

**Source of truth:** [repository workflow](https://github.com/jklock/wolkaraforever/blob/main/development/guides/REPOSITORY_WORKFLOW.md)
**Last reviewed:** 2026-10-30
