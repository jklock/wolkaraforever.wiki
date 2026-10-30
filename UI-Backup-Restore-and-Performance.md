# UI Backup, Restore, and Performance

Back up and restore only the documented UI configuration. Keep backups separate from game data and do not replace the mixed-state game configuration wholesale when changing graphics or input settings.

Performance overlays and simulator traces are diagnostics, not a claim of device frame rate or gameplay performance. Use the documented device evidence protocol for physical conclusions.

## Device and render profiles

**Device profile** selects Automatic (recommended) or a preview of a known device profile. An unrecognised device uses a conservative fallback rather than an invented profile. **Render profile** offers only the levels measured for that profile; a change applies at the next game start. Restore performance defaults returns to Automatic and removes only WolkaraForever profile keys.

The Performance Overlay is off by default and can display frame rate, frame time, thermal state, battery, memory, and Low Power Mode while the game runs. WolkaraForever also lowers its own frame loop while backgrounded; iPadOS remains in control of background execution.

## Safe UI recovery

- **Backup WoW UI Configuration** creates a verified archive of `WTF` excluding `Backups` and `Interface`.
- **Restore WoW UI Configuration** snapshots current state before restoring a selected archive.
- **Reset to Default Graphical Settings** backs up first, then removes only graphics and display settings from `WTF/Config.wtf`.
- **Gamepad UI** writes only `GamePadEnable`; it never creates or replaces bindings.

Run these actions only when no update, launch preparation, or session is active.

**Source of truth:** [using the launcher](https://github.com/jklock/wolkaraforever/blob/main/docs/USING_WOLKARAFOREVER.md) and [features](https://github.com/jklock/wolkaraforever/blob/main/development/technical/FEATURES.md)
**Last reviewed:** 2026-10-30
