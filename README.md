![VIctory 4 GB — adaptive memory and GPU command submission](docs/images/banner.svg)

<p>
  <img src="docs/images/badge-version.svg" alt="version 0.6.1">
  <img src="docs/images/badge-target.svg" alt="target 20 FPS">
  <img src="docs/images/badge-tests.svg" alt="Part 8 suites: 163 passed">
  <img src="docs/images/badge-platform.svg" alt="Windows x64, Direct3D 12">
  <img src="docs/images/badge-license.svg" alt="GPL-3.0-or-later">
</p>

**VIctory 4 GB** runs an Xbox Series title on Windows x64 using files you supply. This fork measures what fits on a 4 GB laptop GPU and publishes the code, settings, measurements, data and charts behind each result. You need your own game files. This independent project has no affiliation with the developer or publisher.

**The target is 20 sustained FPS at the same graphics settings.** The new `dathi` profile averaged **10.92 FPS on the route** and **16.02 FPS with the boat stationary** on a 4 GB RTX 3050 Laptop. Only **86 of 4,042 stationary frames** finished in 50 ms or less. The profile still falls short of the target.

**En español** · La opción `dathi` conserva la calidad media. La última medición dio **10,92 FPS en movimiento** y **16,02 FPS con la lancha quieta**. Todavía hay pausas y algunos materiales aparecen tarde. [El panel local](tools/monitor/README.md) permite revisar ambas escenas, comparar registros y guardar las mediciones del momento.

**Data and charts:** [statistics index](docs/STATISTICS.md) · [data files](docs/data/) · [images](docs/images/) · [architecture](docs/architecture.md) · [changelog](CHANGELOG.md)

## Key numbers

| Metric | Value | Source |
| --- | --- | --- |
| Performance target | 20 FPS sustained | Not reached yet |
| Dathi v17 release — route | 10.92 FPS · 1,743 frames / 159.62 s | RTX 3050 Laptop 4 GB, 14 Dec 2026 |
| Dathi v17 release — stationary boat | 16.02 FPS · 4,042 frames / 252.24 s | Same run; 86/4,042 frames ≤50 ms |
| Latest milestone | **v0.6.1 · Part 8** | GPU synchronisation, cross-queue reliability and crash recovery |
| Final 240 s GTA VI run | 26,836 requests · 39,337 parts · 0 failures | Startup screen; no playable world |
| Submission benchmark (CRITICAL) | 6.2 KiB max estimated payload vs 100.0 KiB static | Estimate, not wired memory; 32 calls, 3,223 µs wall |
| Repository size | 11 packages · 233 Rust files · 216,709 lines | 9 library crates + app + xtask; 1,281 `#[test]` attributes; see [code_stats.csv](docs/data/code_stats.csv) |
| Verified Part 8 suites | 163 passed · 5 ignored · 0 failed | Plus pre-existing unrelated Wine/D3DMetal failures; see [test_results.csv](docs/data/test_results.csv) |

## Pick the right branch

You are reading **`codex/fps20-4gb`**. This branch includes the live monitor, the updated window title, adaptive memory (Part 6), adaptive GPU submission (Part 7) and GPU synchronisation/recovery (Part 8). The game build and the companion dashboard have independent versions.

| Branch | Purpose |
| --- | --- |
| [`codex/fps20-4gb`](https://github.com/Dathinel/victory-4gb/tree/codex/fps20-4gb) | Dathi launcher profile, water and decal fixes, window title, performance monitor, adaptive memory and timing experiments. The name refers to the performance target. |
| [`codex/watch-ranges-4gb`](https://github.com/Dathinel/victory-4gb/tree/codex/watch-ranges-4gb) | Measured 4 GB build used in the December comparison. |
| [`coolfox-4gb`](https://github.com/Dathinel/victory-4gb/tree/coolfox-4gb) | Launcher and renderer baseline. Includes the 4 December memory changes. |
| [`main`](https://github.com/Dathinel/victory-4gb/tree/main) | Separate fxceless-based line. For its build commands see [Running main](#running-main). |

The [30 November release](https://github.com/Dathinel/victory-4gb/releases/tag/4gb-2026-11-30) predates the December changes. Build the desired branch from source. See [Release status](#release-status) for the blocked GitHub publication and release details. The Rust package and executable are still named `victory` and `victory.exe` so existing scripts continue to work.

## Performance dashboard

![Frame rate benchmarks: route and stationary boat against the 20 FPS target](docs/images/fps-benchmarks.svg)

### Dathi Build v17 · release on the RTX 3050 Laptop

Measured [`07b3fb6`](https://github.com/Dathinel/victory-4gb/commit/07b3fb6f045c0974d809839366454b9e8db6b922) on 14 December 2026. Series S, medium graphics, Dathi preset, copied save, previously used cache. The regular release executable ran without frame capture or GPU command profiling; the local reader sampled hardware in parallel. Both windows start after the underwater lighting program has bound and the initial pipeline queue reports zero pending; startup time is outside both windows.

| Window | Frames | Seconds | FPS | Interval range | Intervals above 14 FPS | Frames ≤50 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Route, first 30 intervals | 1,743 | 159.62 | 10.92 | 5.95–16.13 | 4/30 | 109/1,743 |
| Stationary boat, next 49 | 4,042 | 252.24 | 16.02 | 14.84–16.77 | 49/49 | 86/4,042 |

The boat took 62.4 ms per frame on average. Preparation averaged 49.4 ms, readback 12.3 ms and queue occupancy 95.6 %. Several tasks overlap and the averages include pauses. The examples in [Monitor v19](tools/monitor/README.md) let you inspect the actual intervals. The comparison to the earlier v14 run changes several factors and cannot establish the effect of one switch.

With captures and diagnostics enabled, the same preset produced 1,908 frames in 157.51 s (12.11 FPS) on the route and 774 in 51.78 s (14.95 FPS) over the next ten intervals. The three water programs showed much less visible tiling after loading than in the earlier capture series. The opening water can still look pale, clothing can resolve late and some character shading is intermittent. The captured run and the longer release run used different cache states.

**Checks** · 441 GPU package tests passed and 39 were ignored. The selected profile suite passed 64 checks on WARP and 64 on the RTX. The selected shader suite passed nine checks in each configuration. Launcher options, release executable, diagnostic build, monitor reader and saved views were checked separately. Experimental indirect command packing remains outside this release.

### Monitor v16 · 4 GB memory and frame pacing

Examples from two development builds with medium graphics, 1280 × 720 output and 640 × 360 internal rendering. The renderer changes are still under evaluation. The monitor includes measured summaries and synchronized NVIDIA samples for v14; GPU memory assigned to the process and total device memory have separate labels. Older logs leave some newer counters empty.

| Run | Scene | Frames | Seconds | FPS | Frames within 50 ms |
| --- | --- | ---: | ---: | ---: | ---: |
| v13 with profiling and A/B changes | Route | 1,789 | 158.28 | 11.30 | 71 |
| v13 with profiling and A/B changes | Stationary boat | 3,951 | 253.54 | 15.58 | 19 |
| v14 release without captures | Route | 1,715 | 159.54 | 10.75 | 68 |
| v14 release without captures | Stationary boat | 3,897 | 252.96 | 15.41 | 36 |

The route uses the first 30 intervals; the boat uses the next 49. On v14 the boat averaged 50.9 ms of submission preparation, including 15.7 ms of copies and 4.3 ms of texture work. The queue was busy for 91.8 % of the measured time. All 49 intervals exceeded 14 FPS. None reached 20. The two runs differ in instrumentation and settings; use matched A/B tests to isolate changes. Monitor v16 checks included 27 Node tests, PowerShell sensor failure and recovery, offline HTML, PNG export and seven viewport widths from 320 to 1440 px.

### Earlier route measurements

**Machine** · RTX 3050 Laptop GPU with 4 GB VRAM, Ryzen 7 7435HS, 24 GB system memory, Windows 11 Pro. Series S, medium, 1280 × 720 output. December benchmark used Rust 1.100.0, x86-64-v3 and release builds with diagnostics. No frame generation.

| Build and setting | Presented frames | Seconds | Average FPS | Lowest interval | Intervals above 14 FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| [`c4a0f0b`](https://github.com/Dathinel/victory-4gb/commit/c4a0f0b1e337c5395af7cb91610e996f4651779e), baseline | 1,605 | 161.65 | 9.93 | 3.07 | 2/30 |
| Same build, GPU fills on | 1,868 | 156.91 | 11.91 | 6.93 | 4/30 |
| [`aa03d6a`](https://github.com/Dathinel/victory-4gb/commit/aa03d6a6988adaa62828782ed6ba80501ea79fe4), GPU fills on | 1,906 | 157.38 | **12.11** | 5.74 | 8/30 |
| Same build plus texture queue hints | 1,856 | 159.04 | 11.67 | 4.77 | 8/30 |

Runs start at the first report with no pending pipelines after the underwater light shader first binds. Each covers 30 successive reports, roughly five seconds each. FPS equals total presented frames divided by elapsed wall time, including stalls. One pass per setting and changing cache contents limit what can be inferred from 11.91 versus 12.11. A separate local experiment combining texture and decode changes averaged 10.27 FPS and was excluded.

**Stationary boat, next 14 intervals only.** With GPU fills enabled, the new build reached 15.46 FPS over 72.11 s without queue hints and 15.84 FPS over 72.73 s with them. The lowest interval was 14.46 and 14.93 FPS. The combined 44-interval averages were **13.16** and **12.98 FPS**. The higher stationary number does not represent boat travel. November measurements used a different setup.

### Dathi Build v9 · live telemetry and A/B results

[`2a69da3`](https://github.com/Dathinel/victory-4gb/commit/2a69da3bd04e4e352af1a4db9c1e51c753b42127) adds the window readout and the [local dashboard](tools/monitor/README.md). The dashboard version identifies the tool; record the game build separately when comparing captures.

| Window, medium settings | Frames | Seconds | Average FPS | Lowest interval | Intervals above 14 FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Route, first 30 reports | 1,813 | 157.88 | 11.48 | 6.06 | 6/30 |
| Stationary boat, next 30 | 2,357 | 155.20 | 15.19 | 13.78 | 29/30 |
| Both windows | 4,170 | 313.08 | 13.32 | 6.06 | 35/60 |

This run alternated four configurations using `VICTORY_AB=6,VICTORY_RELAY_EACH,VICTORY_HEAP_SYNC_ON_WAIT`. **No interval reached 20 FPS.** The slowest route interval had 49 % queue occupancy and 62.5 ms/frame with no VIctory work queued. Queue occupancy and total GPU utilization are different counters. The first switch lets the CPU observe the first ready signal before processing later readbacks; the second can wake the descriptor worker during a read wait. Both default to off. Across six complete stationary cycles, excluding the first second of each phase, control averaged ≈15.21 FPS, first switch 15.23, second 15.17 and both 15.37. Both switches together beat control in only three of six cycles; there is no demonstrated sustained speedup. A separate timing pass on `aa03d6a` measured 51.03 ms/frame across GPU commands in ten stationary reports: indirect 27.16 ms, dispatch 19.01 ms. Instrumentation slows the run. **Verification** · 423 GPU crate tests passed plus one separately selected GPU test; v9 monitor passed 12 Node tests.

FPS rows for this section, including capture and six-cycle A/B phase means, are in [`docs/data/fps_benchmarks.csv`](docs/data/fps_benchmarks.csv). GPU command timing components are in [`docs/data/gpu_command_breakdown.csv`](docs/data/gpu_command_breakdown.csv).

## Part 8 · GPU synchronisation and crash recovery (v0.6.1)

Part 8 adds a bounded, pure-std sync tracker (`crates/victory-gpu/src/sync.rs`) for every host submission, queue kind, dependency, fence, resource and recovery action. Submission states are `CREATED → RECORDED → QUEUED → SUBMITTED → EXECUTING → COMPLETED`, with explicit terminal `FAILED`, `CANCELLED` and `TIMED_OUT`; invalid transitions are rejected and diagnosed. Host submissions, title queue waits/signals, async-lane work and upload-ahead copy batches are linked through queue ids and unique fence keys. Virtual fences use unique keys (never recycled addresses), accept only monotonic values, treat duplicates idempotently and ignore stale signals; failure is stored separately, never advances completion, wakes CPU waiters and makes `SetEventOnCompletion`/`Signal` return `E_FAIL`. Host and copy-worker waits replace infinite waits with bounded slices that check fence failure and device removal. Soft timeout is 10 s (`VICTORY_SYNC_TIMEOUT_MS`) and hard timeout 60 s (`VICTORY_SYNC_HARD_TIMEOUT_MS`): only work waiting on dependencies, fences or queue state hard-fails and stalls; live GPU execution gets slow warnings. Recovery is L1 isolated submission failure with dependent/fence propagation, L2 queue stall with held/async work dropped and no unsafe resume, L3 device loss with new work refused and waiters failed when completion is unknown (`resume_queue` and device creation refuse; no Metal reset), and L4 fatal host failure with a bounded 4 KiB crash snapshot written before marking the device lost. Resources referenced by GPU work are `Abandoned`, not reclaimed, until confirmed completion or device termination; `reclaim_resource` refuses live or unknown ownership. The upload-ahead copy worker no longer calls `finish` on failure, so a failed copy cannot mark an upload `DONE`. Full design, limits, tests and measured overhead are in [`docs/GPU_SYNCHRONISATION.md`](docs/GPU_SYNCHRONISATION.md).

**Proven vs simulated:** 20 deterministic tracker tests use simulated queues/fences/failures and prove state-machine, ordering, propagation, timeout and bound logic, not Metal hardware recovery. Real path checks are the existing host/queue/fence integration tests and any Wine D3DMetal launch. The string `Unsignaled CrossQueueBarrier` was not found in the repository or saved logs; the saved earlier crash was `MTL4CommandQueueErrorDomain` Metal queue OutOfMemory then `0xc0000005`. Part 7's final 240 s run stayed on the startup screen (26,836 requests, 0 failed fences, one flight in the air at timeout). **Part 8 GTA VI direct launch (final build, 180 s, Wine D3DMetal, Apple M3 8 GB):** stayed on the startup screen at 30.0 fps and 13 draws/frame with 0 dropped frames, 0 failed fences (last diagnostic window: 124 requests, 152 parts, 0 failures, 124/124/0 fences), 26 shaders from cache, 0 compile failures, pressure ELEVATED (3 transitions), accounted host 829 MB (textures 797 MB, shadow 32 MB) and GPU 512 MB; no Metal error appeared before the timeout. It did not reach Prestream, a scene change or a playable world. An earlier run before the final audit fixes reached a low-draw loading state under CRITICAL pressure and hit the same Metal `MTL4CommandQueueErrorDomain` OutOfMemory at about 143 s, then exited with code 1; it logged no `Unsignaled CrossQueueBarrier` and no Elvora device-lost diagnostic. D3DMetal does not deliver that Metal OOM error through D3D12, so it remains unfixed. Part 8 does not claim to fix the old crash or world loading; see [`docs/RELEASE_STATUS.md`](docs/RELEASE_STATUS.md).

## Part 7 · Adaptive Metal command submission (v0.6.0)

![Adaptive memory to command submission pipeline](docs/images/architecture.svg)

Command submission now responds to Part 6 memory pressure, recorded command counts, resource references and an estimated payload instead of one static 16-list/4096-command cap. `victory-gpu/src/submit.rs` owns the planner, limits, counters and throttled diagnostics; `Host::submit` still sends **one queue, in original order, with one fence `Signal` after the last part**. It cuts only at run boundaries (title cuts or a limit), or between a two-list run's prelude and its own list when that run alone exceeds a limit. A single closed command list is atomic and stays an oversized part. Empty parts issue no call. Under CRITICAL, late title submissions drain prior flights before preparing and count as deferred; title work is never rejected.

| Pressure | Runs | Lists | Commands | Refs | Estimated payload | Whole-copy min | Slot cap | Evict after | Evict most |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| NORMAL | 0 | 16 | 4,096 | 1,024 | 256 KiB | 16 MiB | 8 | none | 0 |
| ELEVATED | 0 | 8 | 2,048 | 512 | 128 KiB | 8 MiB | 4 | 8 s | 8 |
| HIGH | 0 | 4 | 1,024 | 256 | 64 KiB | 4 MiB | 2 | 1.5 s | 16 |
| CRITICAL | 1 | 2 | 512 | 128 | 32 KiB | 4 MiB | 0 | any | 32 |

Estimated payload is `commands × 64 B + refs × 16 B`. It is an **estimate**, never measured Metal wired memory; Metal descriptor and wired-memory values are not exposed by D3D12/D3DMetal. Two or more earlier outstanding submissions or a Part 6 reservation step one pressure state down; four outstanding step two. Environment overrides: `VICTORY_SUBMIT_RUNS`, `VICTORY_SUBMIT_LISTS`, `VICTORY_SUBMIT_COMMANDS`, `VICTORY_SUBMIT_REFS`, `VICTORY_SUBMIT_PAYLOAD_KB` (0 = no cap); `VICTORY_SUBMIT_ADAPTIVE=0` restores 16 lists/4096 commands. Full policy rows are in [`docs/data/pressure_policies.csv`](docs/data/pressure_policies.csv).

### Submission benchmark

![Adaptive submission benchmark: estimated payload, commit time and wall time](docs/images/submission-benchmark.svg)

Ignored Wine benchmark (`submit::tests::measure_submission_splitting`), 32 host lists each with one real 4-byte copy and 100 counted commands. The original static row runs legacy limits through the current code path, not a separately built old binary.

| Policy | Parts | Max lists | Max commands | Max estimated payload | Total commit µs | Total wait µs | Wall µs |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Original static (16/4096) | 2 | 16 | 1,600 | 100.0 KiB | 5.9 | 456.7 | 510 |
| Adaptive NORMAL | 2 | 16 | 1,600 | 100.0 KiB | 6.4 | 449.5 | 483 |
| Adaptive ELEVATED | 4 | 8 | 800 | 50.0 KiB | 6.0 | 469.6 | 499 |
| Adaptive HIGH | 8 | 4 | 400 | 25.0 KiB | 13.1 | 627.1 | 695 |
| Adaptive CRITICAL | 32 | 1 | 100 | 6.2 KiB | 32.6 | 3,095.8 | 3,223 |

Planning costs 263 ns per 32-run request; host list creation about 29 µs each. CRITICAL's 32 calls add about 2.7 ms wall in this tiny-work run. Latency varies between runs; this is not proof of a speedup. A synthetic plan from six Part 5 baseline shapes (estimated 64 refs each) gives 8/9/9/9 parts and 3/4/6/6 oversized atomic runs, with a maximum 22,656-command atomic part. Data: [`submission_benchmark.csv`](docs/data/submission_benchmark.csv).

### GTA VI direct launch under Wine (240 s runs)

![GTA VI final 240 second run: requests by pressure, memory, and part size vs cap](docs/images/gta-vi-dashboard.svg)

**Final full run** (final binary, `RUN_EXIT=124` timeout): stayed on the startup screen at 30.0 fps (steady logged value), 13 draws/frame and 0 dropped frames. It did not reach Prestream, a scene change or a playable world. It had 17 pressure transitions (9 rises, 8 falls, ELEVATED/CRITICAL; final ELEVATED), 26,836 requests, 53,269 lists, 148,156 commands, 412,093 refs, 39,337 parts, 6,667 split requests, 8 oversized atomic runs, 9,236 deferred submissions and 0 failures. Fences: 26,836 signalled, 26,835 completed, 0 failed; the last flight was in the air when the timeout killed the process. Max request: 5 lists/757 commands/669 refs/56.2 KiB estimated. Max part: 5 lists/756 commands/666 refs/56.1 KiB estimated. Max preparation/commit/GPU wait: 31.6 ms/3.6 ms/119.2 ms. Requests by pressure NORMAL/ELEVATED/HIGH/CRITICAL: 4/14,506/0/12,326. Final accounting: host 829 MB (shadow 32 MB, textures 797 MB), GPU 448 MB (texture pool), system card in use 1,802 MB, reclaimed 1,152 MB in 11 passes, 8/8 admissions, 0 evictions.

**Earlier run** of the same submission behaviour reached 2,855 frames, a last logged 2.0 fps (500.5 ms/frame, not an average) and 267 host pipelines, then Metal 4 queue completion reported 20 `Insufficient Memory (kIOGPUCommandBufferCallbackErrorOutOfMemory)` errors and the title crashed with unhandled `0xc0000005` after about 3 minutes (duration inferred from log timestamps). At the last memory line: host 2,025 MB (textures 1,913 MB, shadow 48 MB, staging 64 MB), GPU texture pool 1,472 MB, RAM short 738 MB, card use 57 % of budget. Its plan had 117 oversized atomic runs and a largest atomic part of 23,397 commands, 19,306 refs and 1,764.0 KiB estimated payload, far above the CRITICAL 32 KiB cap because one closed command list cannot be split at submission time. Neither run logged `IOGPUCommandDescriptor` or `required > max`.

**Remaining blockers:** splitting inside one closed command list is not implemented (recording-time splitting is needed), and the earlier crash's Metal queue OutOfMemory occurred under host-texture plus texture-pool memory exhaustion. Splitting reduced multi-run groups but did not fix world loading. Do not treat Part 7 as fixing the playable world. Data: [`gta_vi_runs.csv`](docs/data/gta_vi_runs.csv), [`gta_vi_part7_windows.csv`](docs/data/gta_vi_part7_windows.csv), [`gta_vi_part7_memory.csv`](docs/data/gta_vi_part7_memory.csv). Run details and limits are in [`docs/architecture.md`](docs/architecture.md#adaptive-command-submission-part-7) and [`CHANGELOG.md`](CHANGELOG.md).

### Synchronisation and failure guarantees

All parts go to the same queue in original order; no signal sits between parts and one fence `Signal` follows the last. Command order, barriers, prelude transitions, resource states, indirect buffers, command signatures and `HostList`/`Detached`/`Flight` ownership are unchanged until the single fence completes. Part 6 reclamation uses the same submission watermark and never sees a split part as separate completion. Failed fence signal, event registration or wait calls call `host::fail` with the error; counters update first. Relay wait errors are counted and retried; device-removed landings fail with the count. Part 8 adds fence failure handling, cross-queue dependency tracking, timeout detection and L1–L4 recovery, described above; Parts 9–10 remain out of scope.

## Part 6 · Adaptive memory management (v0.5.0)

Part 6 introduced four pressure states (NORMAL/ELEVATED/HIGH/CRITICAL) from the card budget's system count, accounted unified memory, residency pressure, RAM shortfall and critical commit. It accounts host shadow, card copies and windows, before twins, shared buffers, host textures, staging, slot pool and texture pool separately; pending retired data is reported apart, never added twice. The once-a-second `adaptive memory:` line reports state, transitions, buckets, reservations, windows, evictions, reclaimed bytes, admissions and latency. Accounting means our own allocated-capacity counters, **not** resident or wired memory.

Default thresholds are 65/78/88 % with 5 points hysteresis; RAM critical is 256 MiB and reserve is total/8 (256 MiB–2 GiB). Each state changes real decisions: whole-copy minimum 16/8/4/4 MiB, slot-pool cap 8/4/2/0, window eviction none/8 s/1.5 s/any age (up to 8/16/32 windows per sweep), pool trim only in CRITICAL, and admission gates by class. Essential and pending work may use the reserve; only Budget or CardBudget refusals try one bounded reclaim pass. Reclamation retires windows through the existing submission watermark, never a global GPU sync. Full details: [architecture Part 6](docs/architecture.md#adaptive-memory-management-part-6).

Benchmark values are in [`adaptive_memory_benchmark.csv`](docs/data/adaptive_memory_benchmark.csv): accounting 21 ns/call, admission core 7 ns, real reserve+release 2.48 µs, 16 fresh windows 743 µs each, cache hit 0.036 µs; under CRITICAL 14 of 16 fresh windows were evicted (57,344 KiB), two held windows stayed, one window rematerialised (4 MiB churn) and 8 pooled buffers (32 MiB) were released by one reclaim pass. Part 6 GTA VI runs stayed on the startup screen; the final run had one NORMAL→ELEVATED transition, 8/8 admissions, 0 evictions and 987 MB host/640 MB GPU accounted memory after 240 s. An alternate run entered CRITICAL and returned to ELEVATED (3 transitions, 448 MB reclaimed in 3 passes). Neither reached the world scene. Rows: [`gta_vi_runs.csv`](docs/data/gta_vi_runs.csv).

## Roadmap and earlier technical work

![Milestones from Part 3 to Part 8](docs/images/roadmap.svg)

- **Part 5 · demand-driven 4 MiB shadow windows.** Large title buffers (≥16 MiB) are not copied whole to the host. Ranges are served by 4 MiB cell windows (`VICTORY_WINDOW_KB` sets a finer grid): an ask inside one cell takes that cell, a cross-cell ask takes a contiguous span or a cached window that holds it, and unaligned/partial asks reuse the smallest cached window that holds them. Root views stay in their cell or an existing window and never copy the buffer whole. New windows supersede only cached windows they wholly contain; windows are reused while held, invalidated on unregister and retired through the submission watermark. Tests and measurements are in [`docs/architecture.md`](docs/architecture.md#shadow-memory).
- **Part 4 · shadow memory accounting.** Separates logical size from allocated host capacity and counts whole copies, range asks, windows materialised/reused/invalidated and released bytes. Small buffers keep whole copies; large buffers use windows.
- **Part 3 · ambient stand-in recovery.** KEEP passes image dimensions as root constants because `vkd3d-shader` 1.18 rejects `GetDimensions` on `RWTexture2D<float3>` with E5005. Cells/points use structured views and `RWByteAddressBuffer` views because vkd3d 1.18 has no structured-buffer stores and D3DMetal mis-addresses structured-buffer `InterlockedExchange` (element `i` at word `i + i/4`). Failed compile/pipeline creation logs the pass and compiler text. Device tests compare each pass and fill/march clamps against a CPU reference. Measurements: RAISE compiles in 36.8 ms (43,308 bytes), `CreateComputePipelineState` 0.11 ms, all passes and buffers 285 ms; a 640 × 360 FILL records in 24 µs (340 µs submitted and waited). Buffers use 765 KB and a 4,096-slot view heap 98 KB. Under Wine the title reached only its account picker with no ambient compile error, so in-game ambient rendering is unconfirmed. Details: [ambient stand-in](docs/architecture.md#ambient-stand-in).
- **ExecuteIndirect clamps and batching.** Both clamps compile with `D3DCompile` for `cs_5_1` (Microsoft `d3dcompiler_47` on Windows, `vkd3d-shader` under Wine) using `RWByteAddressBuffer` and atomics, avoiding indexed `groupshared` stores and structured-buffer stores; root signatures are built in code. Tests check shader model, binding registers and the old E5017 pattern. Host device tests cover sequential records, count buffers, empty/split batches, wide-dispatch clamp, batch/window paths and read-back after a fence. `indirect::stats` counts requests, validated executions, records, individual/windowed/batched executions, submitted draws/dispatches, drops by reason and clamp failures; a submitted execution is never counted as a GPU completion. Measurements: 256 single-record dispatches cost 4.81 ms one at a time vs 2.38 ms in one batch; 2,355 dispatches cost 9.11 ms one clamp each vs 3.02 ms in batches of 48, so batching heuristics stay. A Wine run reached the account picker at 30 fps with 13 draws/frame and `indirect=0`; the world scene of the failing log (`frames=27 ... draws=3 dropped=230 indirect=239`) was not reached. Details: [indirect execution path](docs/architecture.md#indirect-execution-path).
- **Other December work.** Dathi profile with async submission, shared ambient gathering, packed illumination copies, bounded texture cleanup, guarded water initialization and decal relocation scan; Monitor v19 memory overruns, command grouping counters and route example; monitor frame pacing, indirect/compute counts, texture pressure, GPU queue timing and synchronized NVIDIA readings; [`aa03d6a`](https://github.com/Dathinel/victory-4gb/commit/aa03d6a6988adaa62828782ed6ba80501ea79fe4) page coverage reuse, pending texture readbacks and optional `VICTORY_TABLED_BITS=1`; [`c4a0f0b`](https://github.com/Dathinel/victory-4gb/commit/c4a0f0b1e337c5395af7cb91610e996f4651779e) in-place readback merge. November: [water lighting](https://github.com/Dathinel/victory-4gb/pull/39) and [ray tracing work selection](https://github.com/Dathinel/victory-4gb/pull/37). Full history: [`CHANGELOG.md`](CHANGELOG.md).

## Repository at a glance

![Repository at a glance: Rust lines by crate and Part 8 test suites](docs/images/codebase-dashboard.svg)

Measured from the v0.6.1 tree with the docs refresh: 11 workspace packages (9 library crates, the `victory` app and `xtask`), 233 Rust files, 216,709 lines of Rust and 1,281 `#[test]` attributes. `victory-gpu` is the largest package (102 files, 120,105 lines, 601 test attributes), followed by `victory-shader` (44 files, 52,048 lines) and `victory-hle` (36 files, 23,978 lines). Full counts: [`code_stats.csv`](docs/data/code_stats.csv).

Part 8 verification under Wine (`test_results.csv`): **163 passed, 5 ignored, 0 failed** across the listed suites: `sync::tests` 20, `fence::tests` 3, `queue::tests` 5, `queue::behind::tests` 4, `submit::tests` 21/1 ignored, `host::submit_tests` 7, `host::late_tests` 4, `host::relay_tests` 4, `host::tests` 13 with descriptor tests skipped, `mem::tests` 16/1 ignored, `indirect::tests::host_*` 9/1 pre-existing ignored, `list::tests` 2, `shadow::` 55/2 ignored with `--test-threads=1`. Library compilation and clippy pass with 0 warnings. The full parallel library run additionally hit pre-existing Wine/D3DMetal failures in `descriptor::host::tests` (2), `pipeline::library` rejected-blob, `resource` depth-twin root signature and `root::tests::malformed_blobs_are_rejected_by_the_host`; those modules are untouched by Part 8 and reproduce individually. It also stalled in unrelated virtual-memory/watch tests; those pass individually. `sync::tests` uses simulated queues/fences/failures, not hardware fault injection.

## Data and images

| Dataset | Contents |
| --- | --- |
| [`project_stats.json`](docs/data/project_stats.json) | Version, file/line/dataset/image counts and headline metrics |
| [`code_stats.csv`](docs/data/code_stats.csv) | Rust files, lines and test attributes by crate, app and xtask |
| [`test_results.csv`](docs/data/test_results.csv) | Part 8 verified test suites and counts |
| [`fps_benchmarks.csv`](docs/data/fps_benchmarks.csv) | Route, boat, capture and A/B phase FPS benchmarks in this README |
| [`gpu_command_breakdown.csv`](docs/data/gpu_command_breakdown.csv) | GPU command timing components for Dathi v9, v14 and v17 |
| [`submission_benchmark.csv`](docs/data/submission_benchmark.csv) | Part 7 before/after sizing and timings |
| [`pressure_policies.csv`](docs/data/pressure_policies.csv) | Part 6/7 policy per pressure state |
| [`adaptive_memory_benchmark.csv`](docs/data/adaptive_memory_benchmark.csv) | Part 6 accounting, admission, window and eviction benchmark |
| [`gta_vi_runs.csv`](docs/data/gta_vi_runs.csv) | Part 5–7 direct-launch summaries; `_note` fields separate final, last-logged and peak values |
| [`gta_vi_part7_windows.csv`](docs/data/gta_vi_part7_windows.csv) | 222 logged Part 7 submission diagnostic windows over 228 s (rate-limited; 6 multi-second gaps) |
| [`gta_vi_part7_memory.csv`](docs/data/gta_vi_part7_memory.csv) | 29 logged memory snapshots from the final Part 7 run |

Charts in [`docs/images/`](docs/images/): `banner.svg`, `architecture.svg`, `fps-benchmarks.svg`, `submission-benchmark.svg`, `gta-vi-dashboard.svg`, `codebase-dashboard.svg`, `roadmap.svg`, plus `badge-version.svg`, `badge-target.svg`, `badge-tests.svg`, `badge-platform.svg` and `badge-license.svg`. All are our own text SVG images generated or written by [`scripts/build-docs.py`](scripts/build-docs.py), with figures taken from these CSV/JSON files; no game assets, screenshots or binary images are stored. Method, sources and caveats: [`docs/STATISTICS.md`](docs/STATISTICS.md). The [asset policy](docs/asset-policy.md) allows only small text files we wrote: CSV only under `docs/data/`, SVG only under `docs/images/`, Python only under `scripts/`, and tool helpers under `tools/`; binary images remain forbidden.

## Build and run the 4 GB version

Use Windows 11 x64, a CPU with AVX2, Visual Studio C++ build tools, a Windows SDK and Rust via rustup. The repository pins Rust 1.98.1; local verification used Rust 1.100.0 and locked dependencies. The optional x86-64-v3 flags below match the test CPU; omit the `RUSTFLAGS` line for a generic build. The GPU needs Direct3D 12, Shader Model 6.6 and mesh shaders.

```powershell
git clone --branch codex/fps20-4gb https://github.com/Dathinel/victory-4gb.git
cd victory-4gb
$env:RUSTFLAGS = '-C target-cpu=x86-64-v3'  # used on the Ryzen test machine
cargo build --release --locked -p victory
```

Choose **dathi** in `Launch-4GB.cmd` or pass the preset to PowerShell. Replace the example path with your own. The first command previews the options; the second starts the game. The existing medium preset remains the default.

```powershell
$Game = 'D:\Games\MyDump\game_scarlett_master.exe'
.\scripts\play-4gb.ps1 -Exe $Game -Quality dathi -Show
.\scripts\play-4gb.ps1 -Exe $Game -Quality dathi
```

Dathi uses 1280 × 720 output, 640 × 360 internal rendering, texture scale 0.25 per dimension and medium draw distance. It keeps water transmission lighting, starts card buffers at 1 MiB, limits them to 640 MiB total and sets fixed texture admission to 600 MiB; updating live textures can temporarily push usage above that budget. The separate low preset reduces draw distance and effects. First runs may be slow while shaders and pipelines compile. The launcher normally removes the early pipeline list before launch to avoid sky and lighting artifacts; `-KeepEarly` preserves it. To reproduce measurements, keep the shader cache warm, use a separate save copy and avoid concurrent GPU workloads.

### Live monitor

For diagnostics counters, build and run with the diagnostics feature, set `VICTORY_LOG=info` and redirect stderr to a log file. Use two PowerShell 7 windows; set `$Game` as above in the first, then start the reader in the second once the log exists.

```powershell
cargo build --release --locked -p victory --features diagnostics
$env:VICTORY_LOG = 'info'
.\scripts\play-4gb.ps1 -Exe $Game -Quality dathi 2> .\victory-session.log
```

```powershell
.\tools\monitor\Watch-VIctory.ps1 -Log .\victory-session.log
```

Use a fresh log filename for each run. If your shell wraps stderr lines, redirect the PowerShell process from a parent shell or capture native stderr directly. The dashboard reads the game log and optionally samples GPU 0 with `nvidia-smi` every two seconds; use `-NoGpu` to skip hardware sampling. Press Ctrl+C to stop the reader. The dashboard changes no clocks and launches no server. Diagnostic builds add overhead; rebuild without `--features diagnostics` for normal play.

### Running main

In a checkout of `main`, use its own launcher. Its `-Scale` argument and diagnostics build differ from the 4 GB launcher.

```powershell
cargo build --locked --profile diag -p victory --features diagnostics
.\scripts\play-4gb.ps1 -Exe 'D:\Games\MyDump\game_scarlett_master.exe' -Build diag -Scale 0.5
```

## Limitations

Faces can still render black, some materials arrive late and interior lighting is incomplete. The 4 GB profile omits rays that cannot be resolved on this path. Dathi v17 translates the previously failing decal relocation program on the tested Wave32 path; this does not establish complete compatibility with every title shader. Loading and scene changes can cause long stalls. Some distant shoreline reflections have rectangular edges. Character clothing and tattoos can show the wrong material during a scene change.

Part 7 limits: a single closed command list is atomic at submission time, so a list above the device limit can still produce `IOGPUCommandDescriptor::prepare required > max`; recording-time splitting is not implemented. Resource refs count entries, not bytes of large copies/uploads. Peak Metal wired memory is not measurable through D3D12/D3DMetal; estimated payload is clearly labelled and never reported as measured wired memory. Policy thresholds come from Part 5 baseline sizes and benchmarked commit/wait overhead, not measured descriptor memory. Under CRITICAL, one-run calls and late-flight drains add commit/wait overhead. Part 8 limits: no Metal device reset or re-creation, Metal command-buffer NSError fields are optional and filled only when the backend supplies them, a live device with a genuinely hung fence keeps warning and waiting, and the tracker adds about 18.00 µs per submission in a Wine debug build (bookkeeping only, not a frame-time result). Neither Part 7 240 s GTA VI run reached a playable world. The Part 9–10 dashboard and final optimisation milestone are not implemented.

## Release status

The latest version is **0.6.1** (Part 8). GitHub publication is **blocked** by repository permissions: branch and tag pushes return HTTP 403 (`remote: Permission to Dathinel/victory-4gb.git denied to Cr3D0o.`), so no remote v0.6.1 release URL or download exists yet. Commit, tag, local artifact path, archive hash and release title are in [`docs/RELEASE_STATUS.md`](docs/RELEASE_STATUS.md).

## Contributing

Report your commit, GPU and VRAM, driver, output size, scaling, cache state, scene, timing window and visible regressions. Compare matched routes and disclose dropped work. Keep original authors and source links when porting changes. Share text and numerical results only. Keep game files, captures, dumps, private logs and keys out of issues and commits. For statistics or chart changes, update the matching CSV/JSON in `docs/data/`, run `python3 scripts/build-docs.py` to regenerate the SVG charts, and run `cargo xtask policy`.

## Credits and license

[Marvisak and the VIctory contributors](https://github.com/Marvisak/VIctory) built the loader, runtime, Direct3D 12 backend and shader recompiler. The two development lines retain separate histories.

- `main` builds on [fxceless/victory-fork](https://github.com/fxceless/victory-fork) (hyphennn), whose [README](https://github.com/Dathinel/victory-4gb/blob/ed8e707bc8a2deb79486764cab27d293d8fa8967/README.fxceless.md) is archived here. Contributors include Kyle Soderlund (#1081, #798), sedzz (#1002, #592, #156, including a commit by ryotdev), Massive-Adrian (#799), Garu667 (#1261) and LeonardoS11 (#1260). UwUCammie's skin-bake texture uploads (#1264) also reached `coolfox-4gb`.
- codec-d/CGBJ built `cool_fox` and its GPU residency system. `coolfox-4gb` includes [DoubleGhosty's continuation](https://github.com/DoubleGhosty/cool_fox) and miaohaixiang1-netizen's NaN and mip controls. [AvatarManz](https://github.com/avatarmanz/VIctory-7900XTX) contributed threaded recording, renderer ports and scaling, with resolution patches from [ZigZagBoi1](https://github.com/ZigZagBoi1/ScarlettPort). [trustno1-coder](https://github.com/trustno1-coder/VIctory-NVIDIA) identified the ray-tracing passes behind the haze.
- [DexNom](https://github.com/DexNom/VIctory) worked on shaders, ray tracing and sparse textures. [Belobug](https://github.com/Belobug/VIctory-Belobug-AMD) contributed lighting and blending fixes, with pipeline work including romainhedouin. [myokex](https://github.com/myokex/victory-amd), Spexivus, joroyt and tightfall improved page guards. Joshua Odom corrected kernel reads. Geckomacabre and cxy0072019-sketch contributed texture readback. HLVM04, atmacafuat and tippythetaidum provided measurements and corrections. Thanks also to [FQY55kai](https://github.com/FQY55kai/ZJOU-VICTORY).

[Dathinel](https://github.com/Dathinel) integrated and tested the 4 GB profiles with [Claude Code](https://claude.com/claude-code) and [Codex](https://openai.com/codex/). On `codex/watch-ranges-4gb`, [`c4a0f0b`](https://github.com/Dathinel/victory-4gb/commit/c4a0f0b1e337c5395af7cb91610e996f4651779e) merges readback ranges. [`aa03d6a`](https://github.com/Dathinel/victory-4gb/commit/aa03d6a6988adaa62828782ed6ba80501ea79fe4) adapts page lookup ideas from Larp's [eyyun](https://github.com/larpcity/larp/commit/56e8ad001364c9a73f36d90db61b56c558f78ed6) and [talfour](https://github.com/larpcity/larp/commit/7d96eac33d2390e20879d9e961f6e989e25ab0ab) and the optional texture queue check from [ImTaneax](https://github.com/ImTaneax/VIctory-RTX3050-4gb/commit/de30f88687931d1d4b3c9e72d96b26e5312b513e).

The v9 relay option draws on Claude Code's local m-relay experiment. Codex implemented and tested the instrumentation, opt-in scheduling changes and dashboard for Dathinel.

The v17 decal relocation uses Larp's [two-pass scan](https://github.com/larpcity/larp/blob/4ec3d53cbb2ec47d6d3f2355ddca75974d89bc05/crates/larp-shader/src/emit/by_hash/defrag_scan.rs). The water changes draw on [gamingwithhomie's Darner port](https://github.com/larpcity/larp/commit/9a42871533c9a9e5968b8291e183c830f7e07cd5), [vanya890's idle-lane checks](https://github.com/larpcity/larp/commit/5abfcb0cc0d32b9e10d3b7e0a999194d9fdddccd) and [crbns / victory-tapin](https://github.com/crbns/victory-tapin/commit/56871bcddfb6d8daba96de297109066f18c75312). Claude Code's earlier local buffer tests guided the 1 MiB threshold. Dathinel and Codex integrated the 4 GB profile, validation and telemetry.

The code uses [GPL-3.0-or-later](LICENSE). The [asset policy](docs/asset-policy.md) excludes `crates/victory-formats/src/bcpack-tables.bin` from that license. Upstream consulted [ivall's XCL](https://github.com/ivall/xcl) (GPL-2.0-only) for behavior only. No XCL code is included.

Original READMEs with full credits and upstream links are preserved at [`main` · `ed8e707`](https://github.com/Dathinel/victory-4gb/blob/ed8e707bc8a2deb79486764cab27d293d8fa8967/README.md) and [`coolfox-4gb` · `fcf6ab3`](https://github.com/Dathinel/victory-4gb/blob/fcf6ab3074e84152277c7d8b1b8f6be21b0ba47a/README.md).
