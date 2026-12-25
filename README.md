# Storage Drawers (Unofficial Marrow Port)

![Storage Drawers on standalone Minecraft 26.4.1 with Marrow](./docs/cover.webp)

Interactive compartment storage for standalone vanilla Minecraft `26.4.1`, written in
Blood for [Marrow](https://marrowmc.com).

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [jaquadro/StorageDrawers](https://github.com/jaquadro/StorageDrawers) (branch `26.3`,
> version `26.3.0.2`, commit `3af5f8e81e381b3aa4c58113362e57b69c3e7e8a`, MIT). It is not
> made by, endorsed by, or affiliated with Justin Aquadro (Texelsaur).

## Features

- **107 blocks and 166 items** (132 visible in the `Storage Drawers` creative tab):
  full and half-depth `1x1`, `1x2`, and `2x2` drawers across all 12 wood types,
  12 wooden trims, 2-tier and 3-tier compacting drawers (full and half), Drawer
  Controller, Controller IO, 2-block Framing Table, 3 Key Buttons, and 13 framed
  variants.
- **Direct front-face interaction:** Right-click a slot to insert your held stack,
  double-right-click to deposit all matching stacks, left-click to take one item,
  and crouch-left-click to take a full stack in both Survival and Creative without
  breaking populated drawers. Crouch-right-click with an empty hand to open the
  drawer screen, or with a trim/drawer to re-trim or re-partition in place.
- **In-world 3D labels and overlays:** Crisp 2D and 3D item icons, Minecraft-font
  quantity counts, status icons (lock, claim, void, shroud, suspend, magnet,
  priority), fill-level bars, missing-slot recesses, and `Illumination Upgrade`
  lighting on all 4 cardinal facings.
- **Compacting drawers:** Automatic 2-way `2x2`/`3x3` recipe lookup backed by a
  single shared `i64` pool so cross-tier extraction can never duplicate items.
- **Framed drawers:** Combine any drawer, trim, controller, or controller IO with
  custom `side`, `trim`, and `front` blocks in the Framing Table (including
  biome-tinted blocks like grass), with live output-slot, 3D tabletop, and
  inventory icon previews plus multiplayer sync.
- **Upgrades, keys, and keyrings:** All 27 upgrades (storage I-VII, one-stack,
  void, creative storage/vending, conversion, redstone/min/max, illumination,
  fill-level, balance-fill, portability, hopper, magnet I-III, remote and remote
  group), 14 keys and the drawer puller, detached drawers, and bundle-style
  keyrings with inline key-icon tooltips.
- **Automation and cross-mod storage:** Vanilla hopper and dropper push/pull,
  comparator analog output, sided direct redstone (strong power upward only),
  and dynamic multi-slot `PortBus` (`.PortIo`) across all drawers, controllers,
  and controller IOs (verified live with Tom's Simple Storage).
- **132 recipes, 53 advancements, 12 locales:** 118 shaped, 9 shapeless, and 5
  stateful `marrow:custom_crafting` recipes (`keyring`, `add_upgrade`,
  `add_detached_upgrade`, `remote_group_upgrade_bound`, `personal_key_cycle`).
- **Safe persistence:** `SDW1` v2 CRC-32-checked world saves and `MCP1` component
  round-trips keep drawer contents, upgrades, framed materials, and enchanted or
  renamed vanilla items intact across break-and-replace and restarts.

See [`PARITY.md`](./PARITY.md) for the full upstream parity manifest and
[`CHANGELOG.md`](./CHANGELOG.md) for release notes.

## Compatibility

- **Minecraft:** `26.4.1` (standalone vanilla, no other mod loader required)
- **Marrow:** `v0.3.8+` (built and verified against post-`v0.3.7` `main` `94aee11e`,
  `sdk: "^0.3.7"`, `SDK_SCHEMA_HASH = 0x64A2ADAA27C2D0CB`)
- **Side:** Both (client and server)

## Build and Test

```bash
marrow check . --strict-wiring
marrow test .
marrow fuse --compile . -o storagedrawers.clot --mc 26.4.1 --release
```

Live E2E scenarios and golden snapshots live under [`tests/e2e/`](./tests/e2e/).

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream Storage Drawers assets and data: MIT, Copyright (c) 2014 Justin Aquadro
  ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
