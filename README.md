# Alternate Current (Unofficial Marrow Port)

An **unofficial Marrow port** of [Alternate Current](https://github.com/SpaceWalkerRS/alternate-current) (`1.9.0`, MIT, by Space Walker) written from scratch in [Blood](https://github.com/anomalyco/blood) for standalone, unmodified vanilla Minecraft `26.4.1`.

> **Status: `BLOCKED_ON_CORE` (unreleased working slice, no `v0.0.1` tag).**
> The complete zero-allocation SoA `WireHandler` solver, all 4 `UpdateOrder` modes, `Profiler`, per-world `Config`, `MCAT` metadata, and live Brigadier `/alternatecurrent` commands are implemented and verified. Live interception of vanilla `RedstoneWireBlock` and `ExperimentalRedstoneUtils` is waiting on a batched `EXT_HOOK_ID_REDSTONE_WIRE` primitive in Marrow core (see [`PARITY.md`](PARITY.md)). Until that lands, `wire_hook_wired` stays `false` and vanilla redstone wire runs untouched (no polling, stubs, or workarounds).

Not made by, endorsed by, or affiliated with Space Walker (`SpaceWalkerRS`) or Mojang/Microsoft.

## What Works Today

- **Zero-allocation SoA `WireHandler` (`wire_handler.blood`, `queues.blood`, `pos_map.blood`, `world_api.blood`):**
  - Exact 3-phase solver (`search_network`, `depower_network`, `power_network`), `find_roots` / `find_roots_around` (with and without `Orientation`), `shouldBreak`, `invalidate` / `revalidate_node`, and `TargetBlock` dual conductor + signal-source handling.
  - Epoch-stamped open-addressed `PosMap` (O(1) clear, backward-shift deletion), intrusive 16-bucket `PriorityQueue`, intrusive live-append `SimpleQueue`, fixed 8-slot `WireConnectionManager`, and stack-safe iterative `transmit_power`.
  - Interruptible `WireOp` batch pump with an exact `UndoRec` rollback journal for synchronous re-entrant wire events and `SET_POWER` no-ops (plus 8-byte `RedstoneCell` and 24-byte `WireOp` binary codecs).
  - Verified `0` steady-state heap allocations via `@budget(max_heap_allocs: 0)` in native release mode.
- **All 4 `UpdateOrder` modes (`update_order.blood`):**
  - `horizontal_first_outward` (default)
  - `horizontal_first_inward`
  - `vertical_first_outward`
  - `vertical_first_inward`
- **Live Brigadier `/alternatecurrent` commands (`commands.blood`, `marrow.blood`):**
  - Requires permission level `1` (`CommandPermissionLevels.LEVEL_MODERATORS`), matching upstream.
  - `/alternatecurrent` - query whether Alternate Current is enabled.
  - `/alternatecurrent on` / `/alternatecurrent off` - enable or disable.
  - `/alternatecurrent updateOrder` - query the active update order.
  - `/alternatecurrent updateOrder <updateOrder>` - set the update order (case-insensitive, with tab-completion for all 4 modes).
  - `/alternatecurrent resetProfiler` - supported in the handler when `alternatecurrent.debug = true` (omitted from the static release Brigadier tree, matching upstream `DEBUG = false`).
- **Per-world config (`config.blood`, `hooks.blood`):**
  - Stored per-world via `marrow.Save` in the exact upstream `alternate-current.conf` `key=value` UTF-8 format (`enabled=...`, `update-order=...`), shared across all dimensions (`Primary` / `Derived`).
  - Optional global defaults for new worlds in `config/alternatecurrent.bcfg`: `alternatecurrent.enabled`, `alternatecurrent.update-order`, and `alternatecurrent.debug`.
- **Profiler (`profiler.blood`):**
  - `AcProfiler` (no-op when disabled, zero-alloc built-in sections when enabled) and `ProfilerResults` with exact upstream log formatting and zero-total division protection.
- **Capabilities:** least-privilege `side: .Server`, `caps: [.WorldRead, .WorldWrite, .Save]`.

## Verification (on Marrow `0.3.7` `snap-58fc9a0b`, MC `26.4.1`)

- `marrow check . --strict-wiring`: passed (`0` violations; DAG: 1 package, 2 edges).
- `marrow test .`: `24/24` passed (22 unit/property/differential/fuzz/budget tests + 2 `marrow.SimHost` integration tests), including:
  - Straight 15-block line, `31x31` (961-wire) grid (421 single-write updates on/off, 4-corner overlap), 3D staircase, one-way vertical (top slab, glass, glowstone, hopper), solid-block cutoff, max 8 simultaneous connections, world height bounds (`-64` / `319`).
  - Lever, torch, repeater, comparator, observer, target block, and redstone block semantics, plus wire-does-not-strongly-power-conductor.
  - Translation invariance (zero locationality) across 16 random 3D offsets and all 4 `UpdateOrder` modes.
  - 4-way Y-rotation symmetry (0, 90, 180, 270 deg) across all 4 `UpdateOrder` modes.
  - Synchronous re-entrancy (`UPDATED`, `ADDED`, `REMOVED`, `shouldBreak` self-remove, mid-line `SET_POWER` no-op) with exact trace equivalence across batch sizes `1`, `2`, `3`, `4`, `11`, `17`, and `4096`.
  - 60 randomized 3D circuits x 12 mutations each (780 checks) against an independent Bellman-Ford fixed-point oracle.
  - `@budget(max_heap_allocs: 0)` under `--engine native --release`.
- `marrow fuse --compile . --release`: passed (`181,760` B `.clot`, `MCAT`, `MCMD`, `MMET`, `assets=1`).
- Live headless Minecraft `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined):
  - `tests/e2e/01_smoke.json` (`1280x720`, `guiScale: 2`, with save/quit/relaunch): `118/118` passed.
  - `tests/e2e/02_ultrawide.json` (`3440x1440`, `guiScale: 3`): `45/45` passed.
  - `tests/e2e/03_nonop.json` (`1280x720`, `guiScale: 2`, survival, `cheats: false`): `20/20` passed.
- Live Minecraft `26.4.1` MSPT benchmark vs vanilla: `pending` (blocked on core hook).

## License & Attribution

- This port is licensed under the MIT License ([`LICENSE`](LICENSE)).
- Upstream Alternate Current is licensed under the MIT License, `Copyright (c) 2022 Space Walker` ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance and asset audit: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
