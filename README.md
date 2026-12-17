# Aether

Aether is a Geometry Dash mod project built with the Geode SDK.

## Current target

- Mod version: `1.0.0`
- Target platform: Android ARM64 (`Android64`)
- Build system: CMake + GitHub Actions
- SDK requirement in this starter: Geode `>=6.1.0`
- Game target declared in `mod.json`: Geometry Dash `2.2091`

**Compatibility note:** the official Geode v6.1.0 release targets the 2.2091 game line. If your installed game reports a different build (for example, 2.209 rather than 2.2091), confirm the exact version before installing or testing this build.

## Build

Push this repository to GitHub. Open **Actions**, select **Build Aether**, and run the workflow (or push a commit). The `.geode` package will be attached to the completed workflow as an artifact.

## Project status

This is the initial build scaffold. It only logs that Aether has loaded; the ClickGUI and modules are not implemented yet.

## Design

Aether uses a calm dark violet/blue palette without neon glow:

- Background: `#0A0A1A`
- Secondary background: `#1A0B3D`
- Primary: `#4B2BB8`
- Accent: `#7A5AD6`
- Text: `#E6F3FF`
