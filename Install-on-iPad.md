# Install on iPad

1. Build the project from source on a Mac with the documented prerequisites.
2. Copy `local.env.example` to ignored `local.env` and supply only your own signing and device settings.
3. Run the read-only preflight, then use `wolkaraforever/tools/install.sh` to build, sign, and install the app.
4. Keep device IDs, signing identities, pairing data, game files, and logs out of commits and issue reports.

Device installation preserves data under the same bundle ID. Do not use raw device commands for game operations; the layer tools record safety baselines.

## Requirements

- Apple-silicon Mac with current Xcode and command-line tools, XcodeGen, and Python 3.
- A paid Apple Developer membership, an unlocked iPad in Developer Mode, and a trusted Mac connection.
- Sufficient free iPad storage (a Forever installation needs roughly 70 GB) and your own eligible account.

## Configure the build

```sh
git clone https://github.com/jklock/wolkaraforever.git
cd wolkaraforever
cp local.env.example local.env
wolkaraforever/tools/install_prerequisites.sh --check
wolkaraforever/tools/device_variables.sh --write
```

Keep the ignored `local.env` values private and stable: the development team, bundle identifier, keychain group, and selected iPad. Stable identifiers allow a later install to replace the app without erasing its data or enrollment.

## Install and repair

Run `wolkaraforever/tools/preflight.sh`, then `wolkaraforever/tools/install.sh` with the iPad unlocked and connected. Approve iPadOS pairing or tunnel prompts. The installer refuses an active game session; use `--replace-running` only after you accept a clean stop. If signing fails, regenerate the project and repair the signing team for both documented targets in Xcode; do not treat generated project settings as durable configuration.

**Source of truth:** [docs/INSTALLATION.md](https://github.com/jklock/wolkaraforever/blob/main/docs/INSTALLATION.md)
**Last reviewed:** 2026-10-30
