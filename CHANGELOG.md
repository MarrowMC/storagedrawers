# Changelog

All notable changes to Storage Drawers (Unofficial Marrow Port) are documented here.

## 2026-12-27 v0.0.3

### Highlights

- A dedicated server shuts the mod down cleanly, without an error and without skipping the rest of the shutdown. ([#5](https://github.com/MarrowMC/storagedrawers/pull/5))
- Framed blocks keep their materials when you pick them with the middle mouse button in Creative. ([#8](https://github.com/MarrowMC/storagedrawers/pull/8))
- Requires Marrow `v0.3.19` or newer.

**Full Changelog**: https://github.com/MarrowMC/storagedrawers/compare/v0.0.2...v0.0.3

## 2026-12-26 v0.0.2

### Highlights

Patch release for Marrow `v0.3.9` (`sdk: "^0.3.8"`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`). Fixes dim 3D drawer overlay lighting in daylight, explicitly enables bundled `c:*` common tags in `marrow.blood`, and ships the item-conservation fixes from [#3](https://github.com/MarrowMC/storagedrawers/pull/3).

### Rendering

#### Bug fixes

- Packed `MeshInstance.light_mat` block and sky light levels with `marrow.pack_mesh_light` (`0..240`) instead of raw `0..15` values, restoring full daylight brightness on trim status icons, fill-level bars, hopper tops, and missing-slot overlays while keeping dark-room `Illumination Upgrade` contrast accurate.

### Item Conservation and Persistence

#### Bug fixes

- Refunded carried cursor stacks on player disconnect (`.PlayerLeave`) and offline world save instead of dropping them on world load ([#3](https://github.com/MarrowMC/storagedrawers/pull/3)).
- Retried and persisted failed `WorldWrite.drop_item` calls in `SDW1` v2 saves behind `SD_SAVE_FLAG_PENDING_DROPS` ([#3](https://github.com/MarrowMC/storagedrawers/pull/3)).
- Checked `WorldWrite.set_player_slot` and `MCP1` mirroring across screen clicks, deposits, and item-consuming interactions with rollback and partial-move accounting ([#3](https://github.com/MarrowMC/storagedrawers/pull/3)).
- Kept drops on committed breaks for drawers and framed blocks without vanilla loot tables, and only suppressed vanilla drops on non-committed Framing Table breaks while always spilling input slots ([#3](https://github.com/MarrowMC/storagedrawers/pull/3)).

### Packaging and Compatibility

#### Improvements

- Added `include_c_tags: true` to `marrow.blood` so `marrow fuse` bundles the `c:*` common tags referenced by Storage Drawers recipes and advancements.
- Bumped `sdk` to `^0.3.8` and verified against Marrow `v0.3.9` (`40b25370`, `SDK_SCHEMA_HASH = 0x4300B5E946B6B30F`).

## 2026-12-25 v0.0.1

### Highlights

Initial full-parity unofficial Marrow port of [Storage Drawers](https://github.com/jaquadro/StorageDrawers) `26.3.0.2` (`3af5f8e8`, MIT) for standalone vanilla Minecraft `26.4.1`. Requires Marrow `v0.3.8+` (verified on post-`v0.3.7` `main` `94aee11e`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`).

All 107 blocks, 166 items, 132 recipes, 16 tags, 18 loot tables, 53 recipe advancements, 6 native `marrow.Ui` screens, and 12 localizations are included with zero external mod loaders.

### Drawers, Interactions, and Controls

#### Improvements

- Added full and half-depth `1x1`, `1x2`, and `2x2` drawers across all 12 wood types, 12 wooden trims, 2-tier and 3-tier compacting drawers, Drawer Controller, Controller IO, 2-block Framing Table, and 3 Key Buttons with exact `MSH2` shapes, `BlockSound` presets, and `MBSP` blockstate properties (`slots`, `part`, `face`).
- Wired direct front-face sub-quadrant interactions in Survival and Creative: right-click to insert, double-right-click to deposit all matching stacks, left-click to extract one item, and crouch-left-click to extract a full stack without breaking populated drawers.
- Added in-place crouch-right-click re-trimming and re-partitioning, crouch-right-click upgrade insertion as a stored item, `drawer_puller` slot removal and return, and `invertShift`/`invertClick` player preferences.
- Added `MBLX` partner-cell placement checks on the Framing Table, piston immovability on storage blocks, and shulker-nesting guards on filled and detached drawers.
- Added actionbar feedback for upgrade errors, remote controller binding, lock/suspend/priority toggles, and personal-key ownership notices.

### Rendering and Framed Drawers

#### Improvements

- Rendered crisp in-world 2D and 3D item icons and Minecraft-font quantity labels on all 4 cardinal facings across full, half, and compacting drawers, with distance fade, concealment, `INF` vending labels, and `Illumination Upgrade` lighting.
- Rendered upstream MIT status icons (lock, claim, void, shroud, suspend, magnet, priority), fill-level bars (with automatic count-label offset), hopper tops, and missing-slot recesses.
- Added all 13 framed block variants with 3-material (`side`, `trim`, `front`) chunk-baked retexturing, biome tinting (such as grass blocks), translucent shading overlays, `marrow:retextured` inventory and GUI preview icons, a 3D Framing Table tabletop preview, and multiplayer `FrameSync` packets.

### Upgrades, Keys, Keyrings, and Crafting

#### Improvements

- Added all 27 upgrades, 14 keys, detached drawers, and 15 keyring variants, including atomic dropped-item pickup for hopper and magnet upgrades and `heavyDrawers` Slowness IV.
- Added all 5 stateful `marrow:custom_crafting` recipes (`keyring`, `add_upgrade`, `add_detached_upgrade`, `remote_group_upgrade_bound`, and `personal_key_cycle`) plus the `keyring` recipe advancement.
- Added bundle-style inventory right-click insertion and removal for keyrings and crouch-use cycling in air.
- Added dynamic hover tooltips across drawers, framed blocks, upgrades (with live config multipliers and bound `[x, y, z]` coordinates), keys, detached drawers, and keyrings with inline item-icon strips.

### Automation, GUIs, and Persistence

#### Improvements

- Exposed every drawer, compacting drawer, controller, and controller IO on dynamic multi-slot `PortBus` (`.PortIo`) backed by a single shared compacting pool, supporting vanilla hoppers, droppers, and cross-mod storage networks (verified live with Tom's Simple Storage).
- Added comparator analog output (`analogOutput = true`) and sided direct redstone output (weak on all 6 faces, strong upward only when `analogOutput = false`).
- Built all 6 native `marrow.Ui` screens (`1x1`, `1x2`, `2x2`, compacting 2/3, and Framing Table) with pixel-snapped 9-slice bevels, slot flags, JEI exclusion rects, `Escape` carried-stack refunds, and session-only state (no ghost screens on reload).
- Added `SDW1` v2 CRC-32-checked world saves and `MCP1` component export/re-interning so contents, upgrades, framed materials, and enchanted or renamed vanilla items survive break-and-replace and restarts.

#### Bug fixes

- Preserved stored drawer contents when re-trimming or re-partitioning triggers an in-place block-place event, and ignored partner-half placement echoes on the Framing Table.
- Resolved exact block facing from packed blockstate metadata on non-player placements such as `/setblock`, and guarded item `meta_id` reads behind the item-meta event flag.
- Aliased transient host-assigned `meta_id` values to existing canonical `MCP1` entries so crafted and stacked items keep their tooltips and component data immediately.
- Switched framed-model shading overlay slots to plain sprite strings so partial-alpha overlays render translucently instead of falling back to the default base texture.

### Credits

Thanks to Justin Aquadro (Texelsaur) and upstream Storage Drawers contributors for the original MIT-licensed mod and assets.
