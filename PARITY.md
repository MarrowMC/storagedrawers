# Storage Drawers Parity Manifest (`PARITY.md`)

- **Mod ID / Repo:** `storagedrawers` (`MarrowMC/storagedrawers`)
- **Upstream:** `https://github.com/jaquadro/StorageDrawers`
- **Pinned branch / version:** `26.3` / `26.3.0.2` (Minecraft `26.3`)
- **Pinned commit SHA:** `3af5f8e81e381b3aa4c58113362e57b69c3e7e8a`
- **License:** MIT (`LICENSE` blob `ff94e860a7e450a807a1d21b353aa8285862f9f3`)
- **Target:** Standalone vanilla Minecraft `26.4.1` on Marrow (audited against snapshot `f2ab81b0`, `SDK_SCHEMA_HASH = 0x04393F27529464E3`)

Status values: `done`, `blocked:GAP-N` (see Core Gap Specs; release `v0.0.1` is held until 0 `blocked` rows remain).

## Summary Counts

| Surface | Upstream `26.3.0.2` | Implemented | Blocked on Core |
|---|---:|---:|---:|
| Placeable blocks (excl. 43 dummy `meta_*` air blocks) | 107 | 107 registered + `MSH2` | Sound/layer/props (`GAP-8`), framed visuals (`GAP-5`) |
| Block items | 107 | 107 | 13 framed dynamic item models (`GAP-5`) |
| Standalone items | 59 | 59 | Keyring vanilla-inv click & tooltips (`GAP-7`) |
| Creative tab (`storagedrawers:storagedrawers`) | 1 (132 visible) | 1 (132 visible) | 0 |
| Recipes (standard shaped / shapeless) | 127 (118 / 9) | 127 | 0 |
| Recipes (custom stateful serializers) | 5 | 5 (pure Blood in `recipes.blood`) | 5 (`GAP-6`) |
| Tags (`minecraft:*` / `storagedrawers:*`) | 16 (3 / 13) | 16 (+ `c:*` via `marrow fuse`) | 0 |
| Loot tables | 15 (+3 keybutton) | 18 | 0 |
| Recipe advancements | 53 | 52 migrated to `26.4.1` | 1 (`keyring.json`, `GAP-6`) |
| GUIs / screens | 6 | 6 (native `marrow.Ui`) | 0 |
| Localizations (`lang/*.json`) | 12 | 12 (expanded, 0 missing `en_us` keys) | 0 |
| Custom sounds / entities / fluids / effects / worldgen / keybinds / commands | 0 | 0 | 0 |

## 1. Blocks (107 total)

| Group | Count | IDs | Properties / Shape | Status |
|---|---:|---|---|---|
| Wooden full drawers (1x1, 1x2, 2x2) | 36 | `{oak,spruce,birch,jungle,acacia,dark_oak,mangrove,cherry,bamboo,crimson,warped,pale_oak}_full_drawers_{1,2,4}` | `facing` (4-way), 5-box 1 px recessed `MSH2`, hardness 3 / blast 4, axe, `IMMOVEABLE` | `blocked:GAP-8` (`SoundType.WOOD`, `isSuffocating`/`isRedstoneConductor`) |
| Wooden half drawers (1x1, 1x2, 2x2) | 36 | `{12 woods}_half_drawers_{1,2,4}` | `facing` (4-way), 8 px half-depth `MSH2`, hardness 3 / blast 4, axe, `IMMOVEABLE` | `blocked:GAP-8` (`SoundType.WOOD`) |
| Wooden trims | 12 | `{12 woods}_trim` | Full cube, hardness 3 / blast 4, axe, `INetworked` | `blocked:GAP-8` (`SoundType.WOOD`) |
| Compacting drawers (full & half, 2 & 3 tier) | 4 | `compacting_drawers_{2,3}`, `compacting_half_drawers_{2,3}` | `facing` + open-tier (`tier=0..2`, upstream `slots=open1..3`), hardness 4 / blast 5, pickaxe, `IMMOVEABLE` | `blocked:GAP-8` (exact `slots` prop name via `TBL_STATE_PROP`) |
| Controller & Controller IO | 2 | `controller`, `controller_io` | `controller` has `facing`; full cube, hardness 4 / blast 5, pickaxe, `IMMOVEABLE` | `done` |
| Framing Table | 1 | `framing_table` | 2-block-wide (`active=false/true`, upstream `part=right/left`), 2-box `MSH2`, hardness 3 / blast 4, axe | `blocked:GAP-8` (`SoundType.WOOD`, `part` prop name, pre-place veto) |
| Key Buttons | 3 | `keybutton_drawer`, `keybutton_quantify`, `keybutton_concealment` | 6-way attached + `powered`, 10x10x2 / 10x10x1 `MSH2`, 10-tick press, toggles adjacent controller/IO | `blocked:GAP-8` (`face` prop for 4 floor/ceiling rotations, cutout `render_layer`) |
| Framed standard drawers | 6 | `framed_{full,half}_drawers_{1,2,4}` | Hidden from creative tab, `FrameData` persisted | `blocked:GAP-5` (dynamic side/trim/front textures) |
| Framed compacting drawers | 4 | `framed_compacting_{drawers,half_drawers}_{2,3}` | Hidden from creative tab, `FrameData` persisted | `blocked:GAP-5` (dynamic side/trim/front textures) |
| Framed trim / controller / controller IO | 3 | `framed_trim`, `framed_controller`, `framed_controller_io` | Hidden from creative tab, `FrameData` persisted | `blocked:GAP-5` (dynamic side/trim/front textures) |
| Internal `meta_*` dummy blocks | 43 | `meta_*` (excluded) | Upstream-only `ModelManager` baking air blocks; not registered | `done` (not needed on Marrow) |

## 2. Standalone Items (59 total)

| Group | Count | IDs | Notes | Status |
|---|---:|---|---|---|
| Storage upgrades | 7 | `{obsidian,copper,iron,gold,emerald,diamond,netherite}_storage_upgrade` | Additive `2/4/8/16/64/256/2048x`, `allowMultiple`, capacity-safe remove & direct swap | `done` (tooltips: `GAP-7`) |
| One-stack downgrade | 1 | `one_stack_upgrade` | Sets base capacity to 1 stack; blocked if stored exceeds new cap | `done` |
| Void upgrade | 1 | `void_upgrade` | Accepts & voids matching overflow; tracks `stored` vs `voided` | `done` |
| Creative upgrades | 2 | `creative_storage_upgrade`, `creative_vending_upgrade` | Mutually exclusive group; `i32.MAX` storage / infinite vending; vending in default `storeDenyList` | `done` |
| Conversion upgrade | 1 | `conversion_upgrade` | `oreTypes x oreMaterials` + `tagAllowList` - `tagDenyList` + `itemEquivalenceGroups` | `done` |
| Redstone upgrades | 3 | `redstone_upgrade`, `min_redstone_upgrade`, `max_redstone_upgrade` | `Combined`/`Min`/`Max` `0..15` formula; direct mode wired via `redstone_set` | `blocked:GAP-3` (comparator `analogOutput=true` & UP-only strong power) |
| Illumination upgrade | 1 | `illumination_upgrade` | Lifts label/overlay light to `illuminationLevel` (default 13) | `blocked:GAP-2` (vanilla lightmap on 3D labels) |
| Fill-level upgrade | 1 | `fill_level_upgrade` | Front-face indicator bar (real upstream PNG overlays) | `done` |
| Balance-fill upgrade | 1 | `balance_fill_upgrade` | Local & network-wide water-filling rebalance with exact conservation | `done` |
| Portability upgrade | 1 | `portability_upgrade` | Exempts filled & pulled drawers from `heavyDrawers` Slowness IV | `done` |
| Hopper upgrade | 1 | `hopper_upgrade` | Collects dropped `ItemEntity` stacks from directly above (respects `suspended`) | `done` |
| Magnet upgrades | 3 | `magnet_upgrade`, `magnet_upgrade_2`, `magnet_upgrade_3` | Tiers 1/2/3 (`[1,1,0]@20`, `[4,2,0]@10`, `[8,3,0]@5`), additive/max, clamped to `[24,8,0]` | `done` |
| Remote upgrades | 4 | `remote_upgrade`, `remote_upgrade_bound`, `remote_group_upgrade`, `remote_group_upgrade_bound` | Bind on controller RMB, re-bind installed remote, auto-unbind on controller break, group BFS | `done` (actionbar msg: `GAP-8`, bound craft: `GAP-6`) |
| Upgrade template | 1 | `upgrade_template` | Crafting ingredient | `done` |
| Detached drawers | 2 | `detached_drawer`, `detached_drawer_full` | `max_stack=1` when full, `DetachedDrawerData` `MCP1`, heavy check, `forceMaxCapacityCheck` | `blocked:GAP-1` (slot-targeted return on multi-slot), `GAP-7` (icon tooltip & shulker guard) |
| Keys & puller | 14 | `drawer_key`, `quantify_key`, `shroud_key`, `personal_key{,_cofh,_ftb,_unlock}`, `suspend_key`, `priority_key{,_p1,_p2,_n1,_n2}`, `drawer_puller` | All toggles, crouch-use priority cycling, 128-bit UUID ownership, admin unlock | `blocked:GAP-1` (`drawer_puller` multi-slot hit) |
| Keyrings | 15 | `keyring` + 14 `keyring_<key>` variants | `max_stack=1`, crouch-use rotate, delegates active key on drawer/controller | `blocked:GAP-7` (vanilla inventory right-click insert/remove & icon tooltip), `GAP-6` (craft) |

## 3. Interactions & Mechanics

| Mechanic | Status | Notes |
|---|---|---|
| Right-click `1x1` front face insert + double-RMB insert all matching (10 ticks) | `blocked:GAP-1` | Implemented in `hooks.blood`; needs `EventHit` for 1 px outer-trim exclusion |
| Right-click `1x2` / `2x2` / `compacting_2` / `compacting_3` sub-quadrant insert + double-RMB | `blocked:GAP-1` | `face_slot_from_hit` & handler implemented/tested; needs `Core.event_hit()` |
| Left-click extract 1 / Shift+LMB extract stack (Survival & Creative, no break, `invertShift`, `invertClick`, 1-tick debounce) | `blocked:GAP-1` | `drawer_left_click_extract` implemented/tested; needs `HOOK_BLOCK_ATTACK` + `Core.event_hit()` |
| Shift + RMB empty hand opens Drawer GUI | `done` | All 5 drawer layouts (1x1, 1x2, 2x2, comp-2, comp-3) |
| Shift + RMB with `*_trim` (re-trim) or standard drawer (re-partition) | `blocked:GAP-1` | `DrawerNode.retrim`/`repartition` implemented/tested; needs `MarrowBlockItem.useOn` dispatch |
| Controller RMB insert held (`allow_empty=true`) & double-RMB deposit-all (`allow_empty=false`) | `done` | Exact 10-tick window, priority-sorted, ownership-checked |
| Controller key toggle & key buttons (via controller or controller IO) | `done` | Drawer, quantify, concealment, suspend, personal, unlock |
| Compacting dynamic 2-way 2x2/3x3 lookup (`MRC2` + `VCAT` + `compactingRules`) | `done` | Rejects 1-way/asymmetric/remainder/non-1-output recipes; single `i64` `pooled_count` |
| Break drops (`KEEP`, `DROP` with `dropStackLimit`, `VOID`) + `suppress_vanilla_drops()` | `done` | `KEEP` interns `MCP1` + `minecraft:max_stack_size=1`; `DROP` uses `remainder_count` on compacting |
| Personal-key anti-grief (interact, GUI, controller, break veto) | `done` | Server-authoritative 128-bit UUID; `Core.cancel_event()` on non-owner break |
| `heavyDrawers` Slowness IV (100 ticks, amp 3, every 60 ticks) | `done` | Uses `WorldWrite.player_effect` |
| Actionbar feedback messages (4 keys) | `blocked:GAP-8` | Needs `WorldWrite.player_message(..., actionbar)` |
| Cross-restart vanilla-component (`meta_id` `1..0x7FFFFFFF`) persistence | `blocked:GAP-8` | Needs host `ComponentInternBridge` persistence or `OP_WR_COMPONENT_READ` |

## 4. Rendering & Visuals

| Feature | Status | Notes |
|---|---|---|
| Blockstates, block models, item models, 166 `items/*.json`, MIT textures | `done` | `textures/gui/*.png` excluded and replaced with native `marrow.Ui` bevels |
| Front-face 3D status icons (lock, claim, lock+claim, void, shroud, suspend, magnet, priority `+1/+2/-1/-2`), fill-level bar, hopper top, missing-slot recess | `done` | Real upstream MIT PNGs via `Assets.read_asset` + `Gpu.mesh_draw_instanced` (`render.blood`) |
| Front-face 3D item icons (2D sprites + 3D block items + `meta_id`) | `blocked:GAP-2` | `collect_face_labels` implemented/tested; intentionally NOT faked with colored squares |
| Front-face 3D quantity text (`CountFormatter.formatApprox`, fade & distance cull) | `blocked:GAP-2` | Needs `Gpu` font atlas / `world_text_draw` |
| `FramingTable` in-world tabletop preview | `blocked:GAP-2` | Needs `Gpu` in-world item rendering |
| Framed-block dynamic `side`/`trim`/`front` textures (world + item) | `blocked:GAP-5` | Needs block-atlas sprite/tint API + dynamic `ItemModel` |

## 5. GUIs, Tooltips & Networking

| Feature | Status | Notes |
|---|---|---|
| `DrawerScreen` (1x1, 1x2, 2x2, comp-2, comp-3, `176x199`) | `done` | Native `theme.SPR_PANEL_LIGHT` 9-slice, 7 upgrade slots, locked-slot tint, status badges, JEI exclusion, full click conservation |
| `FramingTableScreen` (`176x166`) | `done` | Source + side/trim/front + output slot, preserves drawer contents/upgrades, JEI exclusion |
| Session-only UI state (no ghost screens) + `Escape` / break refund | `done` | Cleared on `on_world_load` and `on_shutdown`; carried stack refunded or dropped |
| Vanilla-screen item tooltips + `DetachedDrawerTooltip` + `KeyringTooltip` | `blocked:GAP-7` | Needs `HOOK_ITEM_TOOLTIP` |
| `NetC2s` / `NetS2c` (`PlayerPrefs`, `ScreenClick`, `ScreenClose`, `CountUpdate`) | `done` | Bounded, server-authoritative, reach/dim/alive/owner/session/rate-limit validated |

## 6. Automation & Cross-Mod Interop

| Feature | Status | Notes |
|---|---|---|
| `PortBus` on plain `1x1` standard drawers | `done` | Single-bucket delta reconciliation, zero stranded items |
| `PortBus` on `1x2`, `2x2`, `compacting_2/3`, `controller`, `controller_io`, `void`/`vending`/locked-empty | `blocked:GAP-4` | Pure `sd_port_{query_slots,insert,extract}` implemented/tested; needs dynamic multi-slot `PortBus` |
| Vanilla hopper / hopper minecart / dropper push & pull | `blocked:GAP-4` | `MarrowBlock.getContainer` currently returns `null` |
| Comparator output (`analogOutput = true`) | `blocked:GAP-3` | Needs `BLK_HAS_COMPARATOR` + `WorldWrite.comparator_set` |
| Direct redstone output (`analogOutput = false`) | `blocked:GAP-3` | `redstone_set` wired; UP-only strong power needs `redstone_set_ex` |
| Piston immovability (anti-dupe) | `done` | `BLK_TICKLESS` omitted -> `PushReaction.IMMOVEABLE` |
| JEI HUD exclusion rects | `done` | Published via `Ui.r#region(..., true)` |

## 7. Recipes, Data & Config

| Feature | Status | Notes |
|---|---|---|
| 118 shaped + 9 shapeless recipes | `done` | Uses `#c:*` tags auto-included by `marrow fuse` |
| 5 custom stateful recipes (`add_upgrade`, `add_detached_upgrade`, `keyring`, `remote_group_upgrade_bound`, `personal_key_cycle`) | `blocked:GAP-6` | Pure Blood in `recipes.blood`; JSONs held out of `data/` pending `HOOK_CRAFT_ASSEMBLE` |
| 16 tags + 18 loot tables + 52/53 advancements | `blocked:GAP-6` | Only `keyring.json` advancement held pending `GAP-6` |
| 12 localizations (`en_us` + 11 translations) | `done` | All 107 blocks + 59 items expanded in `en_us.json` (0 missing keys, 0 em dashes) |
| All `ModCommonConfig` + `ModClientConfig` options | `done` | `config.blood` + `on_config_reload` |
