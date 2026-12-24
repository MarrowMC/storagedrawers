# Storage Drawers (Unofficial Marrow Port)

Interactive compartment storage for standalone vanilla Minecraft `26.4.1`, written in
Blood for [Marrow](https://marrowmc.com).

> **Unofficial port:** This project is an independent, unofficial Marrow port of
> [jaquadro/StorageDrawers](https://github.com/jaquadro/StorageDrawers) (branch `26.3`,
> version `26.3.0.2`, commit `3af5f8e81e381b3aa4c58113362e57b69c3e7e8a`, MIT). It is not
> made by, endorsed by, or affiliated with Justin Aquadro (Texelsaur).

## Status

In progress. All 107 blocks, 166 items (107 block items + 59 standalone items),
127 standard crafting recipes, 16 tags, 18 loot tables, 52 recipe advancements,
12 expanded localizations, full drawer/compacting/controller/upgrade/key/keyring/
detached-drawer/framing-table simulation, 6 native `marrow.Ui` screens, binary save
and `MCP1` component codecs, and 3D status/indicator overlays are implemented and
tested in Blood.

Release `v0.0.1` is intentionally held until the remaining Marrow core SDK gaps
tracked in [`PARITY.md`](./PARITY.md) land (left-click block attack hook + sub-block
hit coordinates, in-world 3D item icon and font rendering, comparator output,
vanilla hopper / multi-slot `PortBus`, framed-block dynamic material textures,
stateful custom crafting recipes, item tooltips / bundle-style inventory clicks, and
block sound/render-layer/state-property/actionbar hooks).

## License

- Port code: MIT ([`LICENSE`](./LICENSE)).
- Upstream Storage Drawers assets and data: MIT, Copyright (c) 2014 Justin Aquadro
  ([`LICENSE-UPSTREAM`](./LICENSE-UPSTREAM), [`THIRD_PARTY_NOTICES.md`](./THIRD_PARTY_NOTICES.md)).
