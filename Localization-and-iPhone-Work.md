# Localization and iPhone Work

Keep app language separate from the game locale. Translate only the launcher material defined by the localization guide; preserve technical identifiers, game settings names, and other protected strings where required.

iPhone profiles and related work remain subject to their documented release and device-evidence boundaries. Do not describe planned work as shipped or device-proven.

## Change process

Find the owning table and key before changing a string. Keep pluralization, formatting placeholders, VoiceOver text, and fallback behavior intact. Run the localization test and the documentation gate before merge. Screenshots and Wiki statements must reflect a verified current UI, not a design mockup.

Reviewers check wording, truncation and large-text behavior, language separation, untranslated protected terms, and that planned iPhone work is clearly marked as planned.

**Source of truth:** [localization guide](https://github.com/jklock/wolkaraforever/blob/main/development/guides/LOCALIZATION.md) and [launcher plan](https://github.com/jklock/wolkaraforever/blob/main/development/uichanges/LAUNCHER_REORGANIZATION_PLAN.md)
**Last reviewed:** 2026-10-30
