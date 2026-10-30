# Compatibility and Evidence

Compatibility claims are tied to evidence at an exact source SHA. A successful source build, structural gate, or simulator test is not proof of an installed app, physical-device behavior, or human-confirmed gameplay.

Read the compatibility matrix and testing guide before reporting a result. Record the execution mode and all relevant device/client versions for any physical claim.

## Evidence levels

| Level | Establishes | Does not establish |
| --- | --- | --- |
| Source | Code and contract behavior asserted by Mac tests | iPad, Metal, tunnel, or gameplay behavior |
| Simulator | Launcher and adapter behavior against fixtures | Physical hardware, memory preparation, or gameplay |
| Device script | The exact scripted result on the named build and device | A general support promise or human gameplay result |
| Human full-game | Only the specific recorded manual procedure | Other devices, builds, accounts, or conditions |

Historical validation records are deliberately dated. Do not convert a prior device run into a current blanket claim. Test sign-in, graphics, controls, voice, add-ons, and recovery yourself for the iPad and game build you intend to use.

**Source of truth:** [COMPATIBILITY.md](https://github.com/jklock/wolkaraforever/blob/main/COMPATIBILITY.md) and [testing guide](https://github.com/jklock/wolkaraforever/blob/main/development/testing/TESTING.md)
**Last reviewed:** 2026-10-30
