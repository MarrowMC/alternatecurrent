# Alternate Current (Unofficial Marrow Port)

![Alternate Current 31x31 live redstone diamond on Minecraft 26.4.1](docs/cover.webp)

An **unofficial Marrow port** of [Alternate Current](https://github.com/SpaceWalkerRS/alternate-current) (`1.9.0`, MIT, by Space Walker) written from scratch in [Blood](https://github.com/anomalyco/blood) for standalone, unmodified vanilla Minecraft `26.4.1`.

Not made by, endorsed by, or affiliated with Space Walker (`SpaceWalkerRS`) or Mojang/Microsoft.

## What It Does

Alternate Current replaces vanilla redstone dust's recursive, location-dependent power updates with a single-pass, flow-directed network solver running over Marrow's batched `RWE1` evaluator (`EXT_HOOK_ID_REDSTONE_WIRE = 10`, `.RedstoneWire`):

- **Much lower redstone dust lag:** Each wire computes its final power in network context and writes its `BlockState` once via fast `LevelChunkSection.setBlockState`, skipping redundant updates to wires, air, and duplicate neighbors.
- **Zero locationality (fixes MC-11193):** Neighbor updates follow the direction of power flow instead of `HashSet<BlockPos>` iteration order. In our live 12-coordinate 2-piston race on `26.4.1`, vanilla split `7 EAST / 5 WEST` while Alternate Current produced `12/12 WEST`.
- **4 configurable `UpdateOrder` modes:** `horizontal_first_outward` (default), `horizontal_first_inward`, `vertical_first_outward`, and `vertical_first_inward`.
- **Deterministic experimental redstone orientation:** Enables `RWE_MODE_DETERMINISTIC_ORIENTATION` so `ExperimentalRedstoneUtils.initialOrientation` uses `WEST` instead of a random direction when `front` is absent.
- **Instant, fail-closed vanilla fallback:** `/alternatecurrent off` releases the `RWE1` handler slot immediately (one volatile load, zero FFM crossings). Marrow also auto-resets to vanilla on disable, quarantine, trap, unload, or shutdown.
- **Zero steady-state heap allocations:** SoA/arena `WireHandler`, epoch-stamped `PosMap`, intrusive 16-bucket `PriorityQueue`, live-append `SimpleQueue`, fixed 8-slot `WireConnectionManager`, Tier-0 inline `5x5x5` prefetch, and Tier-1 chunk-aligned `16x5x16` `RWE1` brick cache (capped at 64 bricks with ring eviction). Verified with `@budget(max_heap_allocs: 0)` under `--engine native --release`.

## Measured Benchmark (Minecraft `26.4.1`)

Measured on standalone Marrow `0.3.8` (`snap-a9c13590`, `SDK_SCHEMA_HASH = 0x32DE21984CBE9946`) running unmodified vanilla Minecraft `26.4.1` (headless `1280x720`, JDK 25 `java-runtime-epsilon`).

- **Hardware:** AMD Ryzen 9 9950X3D (16C/32T), 96 GiB RAM, Windows 11 (`10.0.26300.0`).
- **Circuit:** 6 stacked `31x31` redstone dust grids (`5,766` wires total; `2,526` wires toggled every 2 game ticks by vertical 2-observer clocks, `smooth_stone` floors, no lamps, `random_tick_speed = 0`, `spawn_mobs = false`).
- **Method:** 100-tick warmup each (AC then vanilla), followed by 5 interleaved A/B runs of `/tick sprint 200` and `/tick query` (100-tick sample) in the same world and JVM, toggling only `/alternatecurrent off` and `/alternatecurrent on`.

| Run | Vanilla sprint MSPT (TPS) | AC sprint MSPT (TPS) | Speedup | Vanilla P50 / P95 / P99 (ms) | AC P50 / P95 / P99 (ms) |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 31.64 (31) | 2.83 (352) | 11.2x | 0.7 / 146.5 / 147.6 | 1.1 / 6.5 / 7.7 |
| 2 | 31.32 (31) | 2.17 (460) | 14.4x | 0.6 / 130.2 / 147.2 | 0.8 / 5.4 / 6.5 |
| 3 | 30.50 (32) | 2.42 (413) | 12.6x | 0.6 / 143.5 / 154.2 | 1.0 / 6.5 / 7.9 |
| 4 | 33.11 (30) | 2.46 (407) | 13.5x | 0.6 / 113.6 / 145.6 | 0.9 / 6.0 / 6.2 |
| 5 | 27.72 (36) | 1.79 (558) | 15.5x | 0.5 / 116.4 / 126.6 | 0.5 / 3.5 / 5.2 |
| **Median** | **31.32 (31)** | **2.42 (413)** | **12.9x** | **0.6 / 130.2 / 147.2** | **0.9 / 6.0 / 6.5** |
| **Mean** | **30.86 (32)** | **2.33 (438)** | **13.2x** | **0.6 / 130.0 / 144.2** | **0.9 / 5.6 / 6.7** |

Notes:
- Because the 2-observer clocks toggle every 2 game ticks, half of all ticks are idle between pulses (captured by `P50`, where AC is slightly higher at `0.9 ms` vs `0.6 ms` during post-sprint sampling). Active pulse and depower ticks dominate `P95` (**21.7x** faster median) and `P99` (**22.6x** faster median).
- Each `31x31` grid toggle executed in `1` `RWE1` dispatch, `6` `probe_box` calls (`16x5x16`, `7,680` cells), and `1` submitted batch (`421` `SET_POWER`, `421` `SHAPE_UPDATE`, `~1,056` `NEIGHBOR_CHANGED` average).
- Across the full benchmark session: `227,682` dispatches, `7,515,955` `WireOp`s (`1,667,160` `SET_POWER`), `30,412,800` probed cells, `0` traps, `0` `submit_fail`, `0` `aborts`, and `0` `HOOK_REENTRY_SKIPPED`.

## Commands

Requires permission level `1` (`CommandPermissionLevels.LEVEL_MODERATORS`), matching upstream:

- `/alternatecurrent` - query whether Alternate Current is enabled.
- `/alternatecurrent on` - enable Alternate Current and claim the `RWE1` handler.
- `/alternatecurrent off` - disable Alternate Current and return immediately to vanilla redstone.
- `/alternatecurrent updateOrder` - query the active update order.
- `/alternatecurrent updateOrder <updateOrder>` - set the update order (ASCII case-insensitive, tab-completes all 4 modes).
- `/alternatecurrent resetProfiler` - handled when `alternatecurrent.debug = true` (omitted from the static release Brigadier tree, matching upstream `DEBUG = false`).

## Configuration

- **Per-world config:** Stored via `marrow.Save` in the exact upstream `alternate-current.conf` `key=value` UTF-8 format (`enabled=...`, `update-order=...`), shared across all dimensions (`Primary` / `Derived`) and persisted on command changes and world save.
- **Global defaults (`config/alternatecurrent.bcfg`):**
  - `alternatecurrent.enabled` (default `true`, applied to newly created worlds)
  - `alternatecurrent.update-order` (default `horizontal_first_outward`, applied to newly created worlds)
  - `alternatecurrent.debug` (default `false`, enables 3-section `AcProfiler` timing and `resetProfiler`)
- **Side & capabilities:** `side: .Server`, `caps: [.WorldRead, .WorldWrite, .Save]`.

## Verification

- `marrow check . --strict-wiring`: passed (`0` violations; 1 package, 2 edges).
- `marrow test .`: `27/27` passed (`23` unit/property/differential/fuzz/budget tests + `4` `marrow.SimHost` tests including `RWE1` hook, `probe_box`, `probe_batch`, 70-brick ring eviction, `HAS_MORE`, `SET_NOOP`, `NESTED`, `ABORT`, and Nether isolation).
- `marrow test . --engine native --release -k zero_`: `4/4` passed (`@budget(max_heap_allocs: 0)`).
- Live headless Minecraft `26.4.1` E2E (`--strict-input --strict-logs --require-runtime`, `0` traps, `0` quarantined, `0` `HOOK_REENTRY_SKIPPED`):
  - `tests/e2e/01_smoke.json` (`1280x720`, `guiScale: 2`, `relaunch=true`): `505/505` passed (`83/83` live `AC_PASS` block/entity assertions, `0` `AC_FAIL`).
  - `tests/e2e/04_locationality.json` (`1280x720`, `guiScale: 2`): `390/390` passed (12-cell MC-11193 race: vanilla `7E/5W` vs AC `12/12 W`; all 4 `UpdateOrder` modes verified with live piston races).
  - `tests/e2e/02_ultrawide.json` (`3440x1440`, `guiScale: 3`): `109/109` passed (`2/2` `AC_PASS`).
  - `tests/e2e/03_nonop.json` (`1280x720`, `guiScale: 2`, survival, `cheats=false`): `20/20` passed.
- Full upstream file-by-file inventory: [`PARITY.md`](PARITY.md) (`22/22`, `100%`).

## Compatibility

Requires standalone Minecraft `26.4.1` and Marrow `v0.3.9+` (post-`v0.3.8` runtime `a9c13590+` with `RWE1` `#695`, `SDK_SCHEMA_HASH = 0x32DE21984CBE9946`).

## License & Attribution

- This port is licensed under the MIT License ([`LICENSE`](LICENSE)).
- Upstream Alternate Current is licensed under the MIT License, `Copyright (c) 2022 Space Walker` ([`LICENSE-UPSTREAM`](LICENSE-UPSTREAM)).
- Full provenance and asset audit: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
