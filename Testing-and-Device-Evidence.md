# Testing and Device Evidence

Run the smallest owning test first, then the relevant suite. `check_layers.sh` establishes layer integrity; it does not establish runtime behavior. Simulator checks do not prove physical device behavior.

For device evidence, record the exact installed build SHA, device, iPadOS version, client build, execution mode, procedure, and result. Do not place private raw logs or device data in the Wiki.

## Core checks

`test_emulation.sh` prepares the layer, runs the layer gate, platform regression suite, and non-UI layer suites. `test_translation_sim.sh` covers UIKit-backed adapters in the simulator. Dedicated launcher, touch, gamepad, voice, localization, archive, and authorization tests own their corresponding behavior.

Use `validate.sh` to create a commit-bound validation record; use `--full` for slow platform suites and `--device` only when an authorized physical-device workflow is required. The record intentionally scrubs device identifiers. Known pristine-platform failures are listed rather than hidden.

## Human work remains human work

A script cannot prove a real microphone utterance, a physical controller button, in-world behavior, account state, or performance perception. Mark those checks not run or record the bounded manual result—never infer them from a simulator screenshot.

**Source of truth:** [testing guide](https://github.com/jklock/wolkaraforever/blob/main/development/testing/TESTING.md)
**Last reviewed:** 2026-10-30
