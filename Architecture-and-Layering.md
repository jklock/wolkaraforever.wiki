# Architecture and Layering

`platform/` is the byte-identical Tolkara upstream base. `wolkaraforever/` is the layer above it: patches and overlays prepare a build tree without modifying the vendored source. The layer gate verifies this boundary.

Read the project map before cross-cutting work; it identifies modules, scripts, tests, overlays, and ownership.

## Main areas

- `runtime/` loads guest images, manages guest memory, carries libraries, and supplies diagnostics.
- `translation/` adapts macOS APIs such as input, windowing, Metal, audio, and Security.
- `authorization/` owns pairing, transport, tunnel, and memory-preparation protocol work.
- `launcher/` is the iPad application; `profiles/` contains data-only application descriptions.
- `wolkaraforever/tools/` owns layer preparation, gates, wrappers, and supported device workflows.

Use generated `build/platform/` to run platform-owned tools. Never edit it or `platform/` as a shortcut; update a patch or overlay mapping instead.

**Source of truth:** [project map](https://github.com/jklock/wolkaraforever/blob/main/development/architecture/PROJECT_MAP.md) and [architecture](https://github.com/jklock/wolkaraforever/blob/main/development/architecture/ARCHITECTURE.md)
**Last reviewed:** 2026-10-30
