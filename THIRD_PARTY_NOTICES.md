# Third-Party Notices and Asset Provenance

This repository is an **unofficial Marrow port** of **Alternate Current** written from scratch in Blood for standalone vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with Space Walker (`SpaceWalkerRS`) or Mojang/Microsoft.

## Upstream Project

- **Name:** Alternate Current
- **Author:** Space Walker (`SpaceWalkerRS`) and contributors
- **Repository:** `https://github.com/SpaceWalkerRS/alternate-current`
- **Pinned branch / version:** `main` (`mod_version = 1.9.0`, targeting Minecraft `26.4`; latest GitHub release tag is `v1.9` at `c665c80d9c7ecc6a09b72dedc5d050af781e112a`)
- **Pinned commit SHA:** `556dff5cf130f35a58d43380b51b42a258fde0e9` (`2026-12-08`, `update to Minecraft 26.4`)
- **Upstream mod ID:** `alternate-current` (Marrow mod ID: `alternatecurrent`)
- **License:** MIT License (`Copyright (c) 2022 Space Walker`), preserved verbatim in `LICENSE-UPSTREAM`
- **License blob SHA:** `dee59d4798a57efb6bd633b6a4ded626aae5e860`
- **Nested license audit:** Scanned all 34 files in the upstream repository at `556dff5cf130f35a58d43380b51b42a258fde0e9`. Zero nested `LICENSE*`, `COPYING*`, `NOTICE*`, `CREDITS*`, or secondary `README*` files exist. No non-permissive assets or bundled Mojang textures exist.

## Included Upstream Assets (MIT)

- `assets/alternate/current/icon.png` (1024x1024 RGBA PNG, 6,801 bytes, git blob SHA `86db83835acd280d78ccc478ead3cf013606da78`): copied verbatim from upstream `src/main/resources/assets/alternate/current/icon.png`, preserving the exact upstream resource path. Original pixel-art AC sine-wave dust outline by Space Walker.

Upstream ships no other resource or data files (no blocks, items, textures, models, sounds, fonts, recipes, tags, or localization files).

## Excluded Upstream Files

- `gradlew`, `gradlew.bat`, `gradle/`, `build.gradle`, `settings.gradle`, `gradle.properties`, `src/main/resources/fabric.mod.json`, `src/main/resources/alternate-current.mixins.json`, and all upstream `.java` files: not copied or executed. All Blood code in this repository is a clean-room implementation for standalone Marrow.

## Algorithmic Credits

As noted in upstream's `README.md`, Alternate Current's flow-directed neighbor update ordering is inspired by theosib's `RedstoneWireTurbo` (MC-81098).
