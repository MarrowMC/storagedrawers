# Storage Drawers Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `storagedrawers` (`MarrowMC/storagedrawers`)
- **Upstream:** `https://github.com/jaquadro/StorageDrawers`
- **Pinned branch / version:** `26.3` / `26.3.0.2` (Minecraft `26.3`)
- **Pinned commit SHA:** `3af5f8e81e381b3aa4c58113362e57b69c3e7e8a`
- **License:** MIT (`LICENSE` blob `ff94e860a7e450a807a1d21b353aa8285862f9f3`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow `v0.3.22` (`sdk: "^0.3.19"` for `WorldWrite.block_set_pick_item`; prior live E2E baseline `94aee11e` / `v0.3.8`)
- **Parity status:** `100%` complete (`0` `todo`, `0` `blocked`).

## Summary Counts

| Surface | Upstream `26.3.0.2` | Implemented | Remaining |
|---|---:|---:|---:|
| Placeable blocks (excl. 43 dummy `meta_*` air blocks) | 107 | 107 (`MSH2`, `MBSP`, `MBLX`, `BlockSound`) | 0 |
| Block items | 107 | 107 (incl. 13 `marrow:retextured` framed items) | 0 |
| Standalone items | 59 | 59 | 0 |
| Creative tab (`storagedrawers:storagedrawers`) | 1 (132 visible) | 1 (132 visible) | 0 |
| Recipes (standard shaped / shapeless) | 127 (118 / 9) | 127 | 0 |
| Recipes (custom stateful `marrow:custom_crafting`) | 5 | 5 | 0 |
| Tags (`minecraft:*` / `storagedrawers:*`) | 16 (3 / 13) | 16 (+ `c:*` via `marrow fuse`) | 0 |
| Loot tables | 15 (+3 keybutton) | 18 | 0 |
| Recipe advancements | 53 | 53 (incl. `keyring.json`) | 0 |
| GUIs / screens | 6 | 6 (native `marrow.Ui`) | 0 |
| Localizations (`lang/*.json`) | 12 | 12 (expanded, 0 missing `en_us` keys) | 0 |
| Custom sounds / entities / fluids / effects / worldgen / keybinds / commands | 0 | 0 | 0 |

## 1. Blocks (107 total)

| Group | Count | IDs | Properties / Shape | Status |
|---|---:|---|---|---|
| Wooden full drawers (1x1, 1x2, 2x2) | 36 | `{oak,spruce,birch,jungle,acacia,dark_oak,mangrove,cherry,bamboo,crimson,warped,pale_oak}_full_drawers_{1,2,4}` | `facing` (4-way), 5-box 1 px recessed `MSH2`, hardness 3 / blast 4, axe, `BlockSound.Wood`, `PUSH_IMMOVEABLE`, `BLK_ATTACK_INTERACT`, `BLK_HAS_COMPARATOR`, `BLK_NO_SUFFOCATE`, `BLK_NO_REDSTONE_CONDUCT` | `done` |
| Wooden half drawers (1x1, 1x2, 2x2) | 36 | `{12 woods}_half_drawers_{1,2,4}` | `facing` (4-way), 8 px half-depth `MSH2`, hardness 3 / blast 4, axe, `BlockSound.Wood`, `PUSH_IMMOVEABLE`, full drawer flags | `done` |
| Wooden trims | 12 | `{12 woods}_trim` | Full cube, hardness 3 / blast 4, axe, `BlockSound.Wood`, `INetworked`, `ITEM_USE_ON_HOOK` | `done` |
| Compacting drawers (full & half, 2 & 3 tier) | 4 | `compacting_drawers_{2,3}`, `compacting_half_drawers_{2,3}` | `facing` + `MBSP` `slots=open1,open2,open3`, hardness 4 / blast 5, pickaxe, `BlockSound.Stone`, `PUSH_IMMOVEABLE`, full drawer flags | `done` |
| Controller & Controller IO | 2 | `controller`, `controller_io` | `controller` has `facing`; full cube, hardness 4 / blast 5, pickaxe, `BlockSound.Stone`, `PUSH_IMMOVEABLE` | `done` |
| Framing Table | 1 | `framing_table` | 2-block-wide `MBSP` `part=right,left`, `MBLX` `PARTNER_CCW_HORIZONTAL` + `PUSH_IMMOVEABLE`, 2-box `MSH2`, hardness 3 / blast 4, axe, `BlockSound.Wood` | `done` |
| Key Buttons | 3 | `keybutton_drawer`, `keybutton_quantify`, `keybutton_concealment` | `MBSP` `face=floor,wall,ceiling` + `facing` + `powered`, 24-variant 10x10x2 / 10x10x1 `MSH2`, `RENDER_CUTOUT`, 10-tick press, toggles adjacent controller/IO | `done` |
| Framed standard drawers | 6 | `framed_{full,half}_drawers_{1,2,4}` | Hidden from creative tab, `Gpu.set_block_materials` (`MAT_MATCH_TINT_INDEX` 0/1/2), `marrow:retextured` item model, `FrameData` persisted, synced over `Net`, and preserved on pick-block via `WorldWrite.block_set_pick_item` | `done` |
| Framed compacting drawers | 4 | `framed_compacting_{drawers,half_drawers}_{2,3}` | Hidden from creative tab, `MBSP` `slots=open1..3`, `Gpu.set_block_materials` + translucent shading overlays + `marrow:retextured` item model | `done` |
| Framed trim / controller / controller IO | 3 | `framed_trim`, `framed_controller`, `framed_controller_io` | Hidden from creative tab, `Gpu.set_block_materials` + `marrow:retextured` item model + `Net` sync + `WorldWrite.block_set_pick_item` pick-block | `done` |
| Internal `meta_*` dummy blocks | 43 | `meta_*` (excluded) | Upstream-only `ModelManager` baking air blocks; not needed on Marrow | `done` |

## 2. Standalone Items (59 total)

| Group | Count | IDs | Notes | Status |
|---|---:|---|---|---|
| Storage upgrades | 7 | `{obsidian,copper,iron,gold,emerald,diamond,netherite}_storage_upgrade` | Additive `2/4/8/16/64/256/2048x`, `allowMultiple`, capacity-safe remove & direct swap, live-config tooltips | `done` |
| One-stack downgrade | 1 | `one_stack_upgrade` | Sets base capacity to 1 stack; rejected if stored exceeds new cap | `done` |
| Void upgrade | 1 | `void_upgrade` | Accepts & voids matching overflow; tracks `stored` vs `voided` | `done` |
| Creative upgrades | 2 | `creative_storage_upgrade`, `creative_vending_upgrade` | Mutually exclusive group; `i32.MAX` storage / infinite vending (`INF` label); vending in default `storeDenyList` | `done` |
| Conversion upgrade | 1 | `conversion_upgrade` | `oreTypes x oreMaterials` + `tagAllowList` - `tagDenyList` + `itemEquivalenceGroups` | `done` |
| Redstone upgrades | 3 | `redstone_upgrade`, `min_redstone_upgrade`, `max_redstone_upgrade` | `Combined`/`Min`/`Max` `0..15` formula; `comparator_set` (`analogOutput=true`) and `redstone_set_sided` (weak all 6, strong `UP` only when `analogOutput=false`) | `done` |
| Illumination upgrade | 1 | `illumination_upgrade` | Lifts front-face 3D item/text/overlay block light to `illuminationLevel` (default 13); verified in sealed dark room | `done` |
| Fill-level upgrade | 1 | `fill_level_upgrade` | Front-face indicator bar (real upstream PNG overlays); count label lifts cleanly to avoid overlap | `done` |
| Balance-fill upgrade | 1 | `balance_fill_upgrade` | Local & network-wide water-filling rebalance with exact conservation | `done` |
| Portability upgrade | 1 | `portability_upgrade` | Exempts filled & pulled drawers from `heavyDrawers` Slowness IV | `done` |
| Hopper upgrade | 1 | `hopper_upgrade` | Atomic `entity_item_take` collection of dropped `ItemEntity` stacks directly above (respects `suspended`) | `done` |
| Magnet upgrades | 3 | `magnet_upgrade`, `magnet_upgrade_2`, `magnet_upgrade_3` | Tiers 1/2/3 (`[1,1,0]@20`, `[4,2,0]@10`, `[8,3,0]@5`), additive/max, clamped to `[24,8,0]`, atomic `entity_item_take`, range/speed tooltips | `done` |
| Remote upgrades | 4 | `remote_upgrade`, `remote_upgrade_bound`, `remote_group_upgrade`, `remote_group_upgrade_bound` | Bind on controller RMB with actionbar message, re-bind installed remote, auto-unbind on controller break, group BFS, bound `[x, y, z]` tooltip, custom crafting | `done` |
| Upgrade template | 1 | `upgrade_template` | Crafting ingredient + tooltip | `done` |
| Detached drawers | 2 | `detached_drawer`, `detached_drawer_full` | `max_stack=1` when full, `ITEM_NO_CONTAINER_NEST` / `ITEM_NO_CONTAINER_WHEN_META`, sub-quadrant pull/return, inline item-icon tooltip, heavy check | `done` |
| Keys & puller | 14 | `drawer_key`, `quantify_key`, `shroud_key`, `personal_key{,_cofh,_ftb,_unlock}`, `suspend_key`, `priority_key{,_p1,_p2,_n1,_n2}`, `drawer_puller` | All toggles, crouch-use priority cycling, 128-bit UUID ownership, admin unlock, sub-quadrant `drawer_puller`, tooltips | `done` |
| Keyrings | 15 | `keyring` + 14 `keyring_<key>` variants | `max_stack=1`, `marrow:custom_crafting` recipe, bundle-style inventory RMB insert/pop (`EV_FLAG_ITEM_STACK_ON_ME`/`ON_OTHER`), crouch-use rotate, inline `TooltipCmdBuilder` key-icon strip | `done` |

## 3. Interactions & Mechanics

| Mechanic | Status | Notes |
|---|---|---|
| Right-click `1x1` front face insert + double-RMB insert all matching (10 ticks) | `done` | Uses `Core.event_hit()` with 1 px outer-trim exclusion and true 20 TPS `server_tick` |
| Right-click `1x2` / `2x2` / `compacting_2` / `compacting_3` sub-quadrant insert + double-RMB | `done` | Exact `face_slot_from_hit` on all 4 cardinal facings (full & half depth) |
| Left-click extract 1 / Shift+LMB extract stack (Survival & Creative, no break, `invertShift`, `invertClick`, 1-tick debounce) | `done` | `HOOK_BLOCK_ATTACK` + `Core.event_hit()`; cancels break on populated front slots in Survival and Creative; trim/sides/empty break normally |
| Shift + RMB empty hand opens Drawer GUI | `done` | All 5 drawer layouts (1x1, 1x2, 2x2, comp-2, comp-3) |
| Shift + RMB with `*_trim` (re-trim) or standard drawer (re-partition) | `done` | `ITEM_USE_ON_HOOK` via `on_item_action`; preserves stored items/upgrades/flags in place |
| Shift + RMB holding an upgrade inserts it as a stored item | `done` | Handled in `on_item_action` on front-face sub-quadrant |
| Controller RMB insert held (`allow_empty=true`) & double-RMB deposit-all (`allow_empty=false`) | `done` | Exact 10-tick window, priority-sorted, ownership-checked |
| Controller key toggle & key buttons (via controller or controller IO) | `done` | Drawer, quantify, concealment, suspend, personal, unlock |
| Compacting dynamic 2-way 2x2/3x3 lookup (`MRC2` + `VCAT` + `compactingRules`) | `done` | 20 verified 2-way rules on `26.4.1` + explicit `clay`/`clay_ball` 4:1; single `i64` `pooled_count` |
| Break drops (`KEEP`, `DROP` with `dropStackLimit`, `VOID`) + `suppress_vanilla_drops()` | `done` | `KEEP` interns raw canonical `MCP1` + `minecraft:max_stack_size=1` + `marrow:materials`; `ITEM_NO_CONTAINER_WHEN_META` prevents shulker nesting |
| Personal-key anti-grief (interact, attack, GUI, controller, break veto) | `done` | Server-authoritative 128-bit UUID; `Core.cancel_event()` + actionbar notice |
| `heavyDrawers` Slowness IV (100 ticks, amp 3, every 60 ticks) | `done` | Uses `WorldWrite.player_effect` |
| Actionbar feedback messages | `done` | `WorldWrite.send_player_message(..., MSG_KIND_ACTIONBAR, ...)` for upgrade errors, remote binding, lock/suspend/priority, and personal-key events |
| Cross-restart vanilla-component (`meta_id` `1..0x7FFFFFFF`) persistence | `done` | `SDW1` v2 exports via `WorldRead.component_export` (cached against eviction) and re-interns/remaps via `WorldWrite.component_merge` on `on_world_load` |

## 4. Rendering & Visuals

| Feature | Status | Notes |
|---|---|---|
| Blockstates, block models, item models, 166 `items/*.json`, MIT textures | `done` | `textures/gui/*.png` excluded and replaced with native `marrow.Ui` bevels |
| Front-face 3D status icons, fill-level bar, hopper top, missing-slot recess | `done` | Real upstream MIT PNGs via `Assets.read_asset` + `Gpu.mesh_draw_instanced` (`MESH_FLAG_CUTOUT \| MESH_FLAG_WORLD_LIT`) |
| Front-face 3D item icons (2D sprites + 3D block items + `meta_id`) | `done` | `Gpu.world_item_draw` (`ITEM_DISPLAY_GUI`, `FLAT_LIGHT \| DEPTH_BIAS`), front-neighbor light + `illumination_upgrade`, verified on all 4 facings and full/half depth |
| Front-face 3D quantity text (`CountFormatter.formatApprox`, fade & distance cull) | `done` | `Gpu.world_text_draw` (`ALIGN_CENTER \| POLYGON_OFFSET \| SHADOW`), `INF` when vending, lifted above fill-level bar |
| `FramingTable` in-world tabletop preview | `done` | `Gpu.world_item_draw` (`ITEM_DISPLAY_FIXED`) with live `marrow:materials` `meta_id` facing the player |
| Framed-block dynamic `side`/`trim`/`front` textures (world + item) | `done` | `Gpu.set_block_materials` (`MAT_MATCH_TINT_INDEX` 0/1/2, biome tinting verified with `grass_block`) + `marrow:retextured` item models + translucent shading overlays |

## 5. GUIs, Tooltips & Networking

| Feature | Status | Notes |
|---|---|---|
| `DrawerScreen` (1x1, 1x2, 2x2, comp-2, comp-3, `176x199`) | `done` | Native `theme.SPR_PANEL_LIGHT` 9-slice, `SLOT_FLAG_*` hints, 7 upgrade slots, locked-slot tint, status badges, JEI exclusion, full click conservation |
| `FramingTableScreen` (`176x166`) | `done` | Source + side/trim/front + `SLOT_FLAG_OUTPUT` live `marrow:retextured` preview, `BLOCK_FULL_CUBE`/`BLOCK_OCCLUDES` validation, preserves drawer contents/upgrades |
| Session-only UI state (no ghost screens) + `Escape` / break refund | `done` | Cleared on `on_world_load` and `on_shutdown`; carried stack refunded or dropped |
| Vanilla-screen item tooltips + `DetachedDrawerTooltip` + `KeyringTooltip` | `done` | `HOOK_ITEM_TOOLTIP` (`tooltip.blood`) with live-config multipliers, bound `[x, y, z]`, sealed contents/upgrades, `Side`/`Trim`/`Front`, and inline `TooltipCmdBuilder` icon strips |
| `NetC2s` / `NetS2c` (`PlayerPrefs`, `ScreenClick`, `ScreenClose`, `CountUpdate`, `FrameSync`) | `done` | Bounded, server-authoritative, reach/dim/alive/owner/session/rate-limit validated; `on_player_join` syncs framed materials |

## 6. Automation & Cross-Mod Interop

| Feature | Status | Notes |
|---|---|---|
| Dynamic multi-slot `PortBus` (`.PortIo`, `PORT_FLAG_DYNAMIC`) | `done` | All drawers (`1x1`, `1x2`, `2x2`, `compacting_2/3`), `controller`, and `controller_io`; single `pooled_count` prevents cross-tier dupes; verified live with Tom's Simple Storage |
| Vanilla hopper / hopper minecart / dropper push & pull | `done` | Backed by `MarrowPortWorldlyContainer` -> `.PortIo`; verified live on standard & compacting drawers |
| Comparator output (`analogOutput = true`) | `done` | `BLK_HAS_COMPARATOR` + `WorldWrite.comparator_set` |
| Direct redstone output (`analogOutput = false`) | `done` | `WorldWrite.redstone_set_sided` (weak on all 6 faces, strong on `FACE_UP` only) |
| Piston immovability (anti-dupe) | `done` | `MBLX` `PUSH_IMMOVEABLE` on all drawers, controllers, controller IOs, and framing tables |
| JEI HUD exclusion rects | `done` | Published via `Ui.r#region(..., true)` |

## 7. Recipes, Data & Config

| Feature | Status | Notes |
|---|---|---|
| 118 shaped + 9 shapeless recipes | `done` | Uses `#c:*` tags auto-included by `marrow fuse` |
| 5 custom stateful recipes (`add_upgrade`, `add_detached_upgrade`, `keyring`, `remote_group_upgrade_bound`, `personal_key_cycle`) | `done` | Registered as `marrow:custom_crafting` and evaluated synchronously via `.CraftEval` (`on_craft_eval`) |
| 16 tags + 18 loot tables + 53 advancements | `done` | Includes `framing_table` `part=right` loot table and `keyring.json` advancement |
| 12 localizations (`en_us` + 11 translations) | `done` | All 107 blocks + 59 items expanded in `en_us.json` (0 missing keys, 0 em dashes) |
| All `ModCommonConfig` + `ModClientConfig` options | `done` | `config.blood` + `on_config_reload` |

## 8. Verification Summary

- `marrow check . --strict-wiring`: `ok: true`, `0` violations, `0` cycles, `0` upward deps.
- `marrow test .`: `19/19` passed (including 10,000-op compacting conservation, GUI click conservation, and `SimHost` tests for all hooks).
- `marrow fuse --compile --release`: `mcnt=277`, `mtag=510`, `mrcp2=132`, `mmdl=461`, `mloc2=2972`.
- Live headless Minecraft `26.4.1` E2E (`--headless --strict-input --strict-logs --require-runtime`, exit `0`, `0` traps, `0` `VerifyError`):
  - `tests/e2e/01_interactions_and_persistence_720p.json`: `759/759` passed (`1280x720`, `guiScale: 2`, `relaunch=true`).
  - `tests/e2e/02_framing_crafting_automation_dark_720p.json`: `593/593` passed (`1280x720`, `guiScale: 2`, `relaunch=true`).
  - `tests/e2e/03_ultrawide_3440x1440.json`: `185/185` passed (`3440x1440`, `guiScale: 3`).
  - Cross-mod `PortBus` co-load with `tomsstorage`: `84/84` passed (`81` nuggets, `24` apples, `16` diamonds, `9` ingots, `1` block exposed via `controller` -> `oak_trim` -> drawers).
  - Gameplay showcase capture (`demo_showcase`): `569/569` passed.

## 9. Excluded Upstream-Only Files

- `textures/gui/*.png` (7 files): replaced by native `marrow.Ui` 9-slice bevels.
- `blockstates/meta_*.json` (43 dummy air blocks): upstream `ModelManager` baking workaround, not needed on Marrow.
- `keybutton_personel.json` (unused misspelled upstream file), `block_config.mcmeta`, `storagedrawers.accesswidener`, `api/`, `buildSrc/`, `tools/`.
- `personal_key_cycle` stays inactive until an FTB Teams provider is present, matching upstream.
