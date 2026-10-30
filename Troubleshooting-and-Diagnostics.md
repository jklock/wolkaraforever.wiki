# Troubleshooting and Diagnostics

Start with read-only readiness checks: `preflight.sh`, `pilot.sh state`, and the documented log capture commands. Use `check_docs.sh` for documentation links and `check_layers.sh` for the layer/platform boundary.

Do not publish device identifiers, game data, credentials, signing information, or raw logs. Include only the minimal sanitized details needed to reproduce a supported issue.

## Safe first steps

1. Keep the iPad unlocked, connected, and trusted; rerun `device_variables.sh --write` if the Mac cannot see it.
2. Run `preflight.sh` before an install and use the exact Xcode signing error for both app targets if provisioning fails.
3. Keep the app foregrounded while it downloads or prepares a launch. A first startup can take several minutes.
4. Open **Settings → Technical details** and preserve the exact message before attempting a recovery.

Do not delete the app as a first repair action. It can remove downloaded game data and enrollment state. The installer also refuses to replace an active session by default, protecting a game-file write from an accidental interruption.

## Useful commands

`check_layers.sh` verifies the layer/platform split. `check_docs.sh` verifies repository documentation links. `pilot.sh state` and `preflight.sh` are read-only readiness checks. These commands diagnose project state; they do not substitute for a physical game test.

**Source of truth:** [installation troubleshooting](https://github.com/jklock/wolkaraforever/blob/main/docs/INSTALLATION.md) and [tooling guide](https://github.com/jklock/wolkaraforever/blob/main/development/guides/TOOLING.md)
**Last reviewed:** 2026-10-30
