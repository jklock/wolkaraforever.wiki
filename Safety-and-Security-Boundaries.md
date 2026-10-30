# Safety and Security Boundaries

The original executable is imported as hash-verified data and is never modified, patched, or re-signed. The project does not automate gameplay, inspect or modify application memory beyond loading, or bypass integrity, licence, or anti-cheat controls.

Keep credentials, signing identities, pairing records, device identifiers, game data, and logs private. The supported execution modes and their signing boundaries are documented in the canonical architecture material.

## Execution modes

Developer service uses the iPad developer service to prepare memory and detach before application code runs. Local signing signs only a locally derived page container with the user's own developer identity. External JIT is an engineering path for TolkaraDiagnostics in which the external tool detaches before guest entry. None of these modes signs game code.

## Non-negotiable boundaries

- Never attach an external debugger after guest entry.
- Never automate gameplay, read or alter game memory beyond loading, or work around integrity checks.
- Never commit or publish credentials, private records, device identifiers, signing teams, or game files.
- Do not uninstall a user's app or interrupt active writes without explicit coordination.

**Source of truth:** [README.md](https://github.com/jklock/wolkaraforever/blob/main/README.md), [AGENTS.md](https://github.com/jklock/wolkaraforever/blob/main/AGENTS.md), and [architecture](https://github.com/jklock/wolkaraforever/blob/main/development/architecture/ARCHITECTURE.md)
**Last reviewed:** 2026-10-30
