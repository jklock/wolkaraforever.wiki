# What WolkaraForever Is

WolkaraForever is the project layer that prepares Tolkara for World of Warcraft Forever on iPad. It adds the launcher, profiles, supported workflows, documentation, and tests while leaving the vendored Tolkara platform byte-identical.

It is not a game distributor, account service, automation tool, binary patcher, or integrity workaround. You build the project yourself and import game data through the supported local workflow.

## Project relationship

Tolkara provides the underlying runtime, translation, authorization, launcher, and test foundations. WolkaraForever carries its product-specific behavior in a separate layer. The prepared build tree is generated from the upstream platform plus this layer, so upstream provenance remains reviewable and platform changes do not silently become product changes.

The launcher provides the Forever installation lifecycle, add-on management, controls and voice configuration, UI recovery, and observability. Availability in source is not an assertion that every feature has passed a physical-device or game session test.

**Source of truth:** [README.md](https://github.com/jklock/wolkaraforever/blob/main/README.md), [NOTICE.md](https://github.com/jklock/wolkaraforever/blob/main/NOTICE.md), and [project map](https://github.com/jklock/wolkaraforever/blob/main/development/architecture/PROJECT_MAP.md)
**Last reviewed:** 2026-10-30
