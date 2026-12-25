# Changelog

All notable changes to the unofficial Marrow port of Alternate Current are documented here.

## 2026-12-25 v0.0.1

### Highlights

- **12.9x Faster Live Redstone Dust on Minecraft `26.4.1`**: Replaced vanilla `RedstoneWireBlock` power propagation with a zero-allocation Blood SoA `WireHandler` running over Marrow's batched `RWE1` evaluator (`.RedstoneWire`). On 6 stacked `31x31` grids (`5,766` wires, 5 interleaved `/tick sprint 200` runs, Ryzen 9 9950X3D), median MSPT dropped from `31.32 ms` to `2.42 ms` (`12.9x` faster) and median P95 dropped from `130.2 ms` to `6.0 ms` (`21.7x` faster). ([#1](https://github.com/MarrowMC/alternatecurrent/pull/1))
- **Non-Locational Redstone (MC-11193) & All 4 Update Orders**: Identical 2-piston conflict circuits across 12 world coordinates split `7 EAST / 5 WEST` in vanilla and resolved `12/12 WEST` under Alternate Current. All 4 `UpdateOrder` modes (`horizontal_first_outward`, `horizontal_first_inward`, `vertical_first_outward`, `vertical_first_inward`) deterministically control direct-vs-far and horizontal-vs-vertical update order. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09), [#1](https://github.com/MarrowMC/alternatecurrent/pull/1))
- **Instant Toggle & Per-World Config**: Moderators (`perm_level >= 1`) can run `/alternatecurrent [on|off|updateOrder [mode]]` with full Brigadier tab-completion and `/execute` support. Settings persist per world across save/quit/relaunch, and `/alternatecurrent off` returns immediately to vanilla redstone with zero FFM crossings. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09), [#1](https://github.com/MarrowMC/alternatecurrent/pull/1))

### Redstone Engine & Runtime

#### Improvements

- Added the initial unofficial Marrow port of [SpaceWalkerRS/alternate-current](https://github.com/SpaceWalkerRS/alternate-current) `1.9.0` (`556dff5c`, MIT) written from scratch in Blood for standalone vanilla Minecraft `26.4.1` (not made by, endorsed by, or affiliated with Space Walker). ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09))
- Wired `.RedstoneWire` (`EXT_HOOK_ID_REDSTONE_WIRE = 10`) with `RWE_MODE_ENABLED | RWE_MODE_DETERMINISTIC_ORIENTATION`, Tier-0 inline `5x5x5` prefetch (0 probe upcalls for single-wire and no-op updates), Tier-1 chunk-aligned `16x5x16` `probe_box` brick cache (64-brick ring-evicted cap, 640 KiB max), `probe_batch` helper, and `prim.FACE_*` to `DIR_*` nibble/direction remapping. ([#1](https://github.com/MarrowMC/alternatecurrent/pull/1))
- Implemented the interruptible 24-byte `WireOp` batch pump (up to `4,096` ops/batch) with lazy final commit, exact `UndoRec` rollback for `RWE_EV_FLAG_NESTED` and `RWE_STOP_SET_NOOP`, `RWE_STOP_HAS_MORE` continuation, and `RWE_EV_ABORT` recovery, keeping `0` steady-state heap allocations (`@budget(max_heap_allocs: 0)`). ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09), [#1](https://github.com/MarrowMC/alternatecurrent/pull/1))
- Verified full live `26.4.1` parity across `31x31` grids, 18-block lines, mid-network break/place, `shouldBreak` (exact 1-dust drop, zero duplication), 3D staircases with solid cutoff and glass, one-way vertical risers (top slab, glass, glowstone, hopper), all vanilla signal sources (lever, torch, repeater, comparator, observer `SHAPE_UPDATE`, dual conductor/source `TargetBlock`, redstone block), powered rails, pistons, and the Nether. ([#1](https://github.com/MarrowMC/alternatecurrent/pull/1))
- Wired per-dimension `WireHandler` instances sharing one world-scoped `AcConfig`, plus optional 3-section `AcProfiler` (`search network`, `depower network`, `power network`) and `RWE1` diagnostic counters when `alternatecurrent.debug = true`. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09), [#1](https://github.com/MarrowMC/alternatecurrent/pull/1))

#### Bug fixes

- Reported the caller's actual invalid token in `no such update order: <value>` (in red JSON text with Brigadier result `0`) instead of upstream's literal argument name `updateOrder`. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09))
- Revalidated stale cached non-wire nodes when a wire is placed at that position during a re-entrant update, and guarded `ProfilerResults` percentage formatting against division by zero when `total_time == 0`. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09))
- Passed `wire_state_id = 0` on `ADDED`/`UPDATED` so `RWE1` `SHAPE_UPDATE` uses the newly written `BlockState` (new `POWER` and preserved connection shape), while preserving `ev.wire_state_id` on `REMOVED`. ([#1](https://github.com/MarrowMC/alternatecurrent/pull/1))

### Commands, Config & Metadata

#### Improvements

- Registered declarative Brigadier `/alternatecurrent` (`MCMD` v1, `perm_level: 1`) with non-op denial, per-world `.msav` persistence in exact `alternate-current.conf` format (with corrupt/oversized/invalid-UTF-8 recovery), and global `.bcfg` defaults. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09))
- Included `MCAT` metadata, verbatim MIT upstream `assets/alternate/current/icon.png`, and `docs/cover.webp`. ([`b1a3a07`](https://github.com/MarrowMC/alternatecurrent/commit/b1a3a07a2caefceac46fe39a371024667b2f7f09), [#1](https://github.com/MarrowMC/alternatecurrent/pull/1))

### Compatibility

- Requires standalone Minecraft `26.4.1` and Marrow `v0.3.9+` (post-`v0.3.8` runtime `a9c13590+`, `RWE1` `#695`, `SDK_SCHEMA_HASH = 0x32DE21984CBE9946`).
- Thanks to Space Walker (`SpaceWalkerRS`) and Alternate Current contributors for the original MIT mod, and theosib for `RedstoneWireTurbo` (MC-81098).

**Full Changelog**: https://github.com/MarrowMC/alternatecurrent/commits/v0.0.1
