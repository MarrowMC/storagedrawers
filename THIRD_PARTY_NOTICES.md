# Third-Party Notices

`storagedrawers` is an **unofficial Marrow port** of Storage Drawers for standalone
vanilla Minecraft `26.4.1`. It is not made by, endorsed by, or affiliated with
Justin Aquadro (Texelsaur) or Mojang Studios.

## Upstream Source and Assets

- **Project:** Storage Drawers (`storagedrawers`)
- **Authors:** Justin Aquadro (Texelsaur) and Storage Drawers contributors
- **Repository:** https://github.com/jaquadro/StorageDrawers
- **Pinned branch:** `26.3` (upstream version `26.3.0.2`, Minecraft `26.3`)
- **Pinned commit SHA:** `3af5f8e81e381b3aa4c58113362e57b69c3e7e8a`
- **Root license:** MIT (`Copyright (c) 2014 Justin Aquadro`), verbatim copy in `LICENSE-UPSTREAM`
- **Root `LICENSE` git blob SHA:** `ff94e860a7e450a807a1d21b353aa8285862f9f3`
- **Nested `buildSrc/LICENSE.md`:** MIT (`Copyright (c) 2021 Jaredlll08`, `Copyright (c) 2024 Texelsaur`), git blob SHA `8623f87597890441c448c61d0e31fcbf74b7e666` (not copied)

## Included Upstream Material

Static resources under `assets/storagedrawers/` and `data/` (blockstates, client item
definitions, models, block and item textures, 12 localization files, recipes, tags,
loot tables, and recipe advancements) are copied from upstream `common/src/main/resources/`
at the pinned commit and adapted for Minecraft `26.4.1` and Marrow.

All `.blood` source files are clean-room implementations written from scratch for Marrow.

## Excluded Upstream Material

- `api/` (legacy third-party API stubs, including `api/thaumcraft/`): not copied.
- `buildSrc/`, `gradle/`, `gradlew*`, `tools/`, `fabric/`, `forge/`, `neoforge/`: not copied.
- `assets/storagedrawers/textures/gui/*.png` (7 files: `detached_tooltip.png`, `drawers_1.png`,
  `drawers_2.png`, `drawers_4.png`, `drawers_comp.png`, `drawers_comp_2.png`, `framing.png`):
  excluded because container sheets derive from vanilla Mojang GUI styling; all 6 screens
  are rendered with Marrow's native `kit_vanilla` / `theme` 9-slice bevels instead.
- `assets/storagedrawers/textures/block/block_config.mcmeta`: legacy non-animation metadata, not copied.
- `assets/storagedrawers/blockstates/meta_*.json` (43 files): upstream internal model-baking
  dummy air blocks, not copied.
- `assets/storagedrawers/blockstates/keybutton_personel.json`: unused upstream blockstate file, not copied.
- Upstream contains zero `.ogg`/`.wav`/`.mp3` sound files and zero bundled font files.
