# VIctory 4 GB · Dathi Build v17 · Monitor v19

**14 December 2026** · RTX 3050 Laptop · Windows x64 · Direct3D 12 · Rust · [Source releases](https://github.com/Dathinel/victory-4gb/releases) · [Credits](#credits-and-license)

VIctory runs an Xbox Series title on Windows using files you supply. This fork measures what fits on a 4 GB laptop GPU and publishes the code, settings and frame times behind each result. You need your own game files. This independent project has no affiliation with the developer or publisher.

**The target is 20 sustained FPS at the same graphics settings.** The new `dathi` profile averaged **10.92 FPS on the route** and **16.02 FPS with the boat stationary** on a 4 GB RTX 3050 Laptop. Only **86 of 4,042 stationary frames** finished in 50 ms or less. The profile still falls short of the target.

**En español** · La opción `dathi` conserva la calidad media. La última medición dio **10,92 FPS en movimiento** y **16,02 FPS con la lancha quieta**. Todavía hay pausas y algunos materiales aparecen tarde. [El panel local](tools/monitor/README.md) permite revisar ambas escenas, comparar registros y guardar las mediciones del momento.

## Pick the right branch

You are reading **`codex/fps20-4gb`**. This branch includes the live monitor and the updated window title. The game build and the companion dashboard have independent versions.

| Branch | Purpose |
| --- | --- |
| [`codex/fps20-4gb`](https://github.com/Dathinel/victory-4gb/tree/codex/fps20-4gb) | Dathi launcher profile, water and decal fixes, window title, performance monitor and timing experiments. The name refers to the performance target. |
| [`codex/watch-ranges-4gb`](https://github.com/Dathinel/victory-4gb/tree/codex/watch-ranges-4gb) | Measured 4 GB build used in the December comparison below. |
| [`coolfox-4gb`](https://github.com/Dathinel/victory-4gb/tree/coolfox-4gb) | Launcher and renderer baseline. Includes the 4 December memory changes. |
| [`main`](https://github.com/Dathinel/victory-4gb/tree/main) | Separate fxceless-based line. For its build commands see [the main branch section](#running-main). |

The [30 November release](https://github.com/Dathinel/victory-4gb/releases/tag/4gb-2026-11-30) predates the December changes. Build the desired branch from source. The Rust package and executable are still named `victory` and `victory.exe` so existing scripts continue to work.

## Build and run the 4 GB version

Use Windows 11 x64, a CPU with AVX2, Visual Studio C++ build tools, a Windows SDK and Rust via rustup. The repository pins Rust 1.98.1. Local verification here used the installed Rust 1.100.0 toolchain and the locked dependencies. The optional x86-64-v3 setting below matches the test CPU. Omit the RUSTFLAGS line for a generic build. The GPU needs Direct3D 12, Shader Model 6.6 and mesh shaders.

```powershell
git clone --branch codex/fps20-4gb https://github.com/Dathinel/victory-4gb.git
cd victory-4gb
$env:RUSTFLAGS = '-C target-cpu=x86-64-v3'  # used on the Ryzen test machine
cargo build --release --locked -p victory
```

Choose **dathi** in `Launch-4GB.cmd` or pass the preset to PowerShell below. Replace the example path with your own. The first command previews the options. The second starts the game. The existing medium preset remains the default.

```powershell
$Game = 'D:\Games\MyDump\game_scarlett_master.exe'
.\scripts\play-4gb.ps1 -Exe $Game -Quality dathi -Show
.\scripts\play-4gb.ps1 -Exe $Game -Quality dathi
```

Dathi uses 1280 × 720 output, 640 × 360 internal rendering, texture scale 0.25 per dimension and medium draw distance. It keeps water transmission lighting, starts card buffers at 1 MiB, limits them to 640 MiB in total and sets the fixed texture admission budget to 600 MiB. Updating live textures can temporarily push usage above that budget. The separate low preset reduces draw distance and effects.

First runs may be slow while shaders and pipelines compile. The launcher normally removes the early pipeline list before launch to avoid sky and lighting artifacts. `-KeepEarly` preserves that list. To reproduce the measurements, keep the shader cache warm, use a separate save copy, and avoid concurrent GPU workloads.

The ExecuteIndirect argument-clamp shaders compile with `D3DCompile` for `cs_5_1`: Microsoft's `d3dcompiler_47` on Windows, `vkd3d-shader` under Wine. Both clamps avoid indexed `groupshared` stores (`E5017: Store to indexed TGSM`) and stores to structured buffers. The clamped arguments go through a `RWByteAddressBuffer`, and the budget is touched by atomics only. The root signatures are built in code, because Wine's compiler embeds no `[RootSignature]`. The tests `indirect::tests::the_clamps_compile`, `the_clamps_compile_to_cs_5_1_with_the_expected_bindings` and `an_indexed_groupshared_store_fails_on_wine` in `victory-gpu` check the shaders, shader model 5.1 and bound registers with the compiler on the machine.

Indirect execution on the host device was checked under Wine on D3DMetal: single and sequential records at different offsets, count buffers bounding the record count, empty and split batches with repeated placement, the wide-dispatch clamp, and the batch and window paths pass with results read back after a fence. The four command-signature kinds are made and cached, and an unknown kind is refused (only dispatch records are executed on the device in the tests). Every indirect execution is counted by stage in `indirect::stats`: requests, validated executions, records given to clamps, individual (including windowed), windowed and batched executions, submitted draws and dispatches, drops with their reason, and clamp build failures. The host logs one `indirect executions:` line a second while there are requests; a submitted execution is never counted as a GPU completion. Measurements and remaining limits are in [docs/architecture.md](docs/architecture.md#indirect-execution-path); 256 single-record indirect dispatches take 4.81 ms clamped one at a time and 2.38 ms in one batch, and at 2,355 dispatches one clamp each costs 9.11 ms against 3.02 ms in batches of 48, so the batching heuristics stay as they were. A run of the title under Wine reached the account picker at 30 fps with 13 draws a frame and `indirect=0` (no indirect request reached the host); that screen issues none, so the world scene of the earlier failing log (`frames=27 ... draws=3 dropped=230 indirect=239`, where `indirect=` counts dropped indirect executions) was not reached.

The ambient stand-in shaders compile with `D3DCompile` for `cs_5_1` under both compilers again. The old KEEP pass asked a `RWTexture2D<float3>` for `GetDimensions`, which `vkd3d-shader` 1.18 refuses with E5005; image sizes now arrive as root constants and are validated before texture access. Cells and points are read through structured views and written through `RWByteAddressBuffer` views of the same buffers, because vkd3d 1.18 has no structured-buffer stores and, on D3DMetal under Wine, a structured-buffer `InterlockedExchange` writes element `i` at word `i + i / 4`. Typed `RWBuffer` shaders crash D3DMetal's pipeline compiler and are not used. A failed compile or pipeline creation is logged with the pass name and the compiler text, never silently disabling the stand-in; `ambient::stats` counts compile attempts, compiled shaders, created pipelines, recorded dispatches and refusals by reason, and the one-second log line says "recorded in lists (not GPU completions)". Tests in `victory-gpu` (`ambient::device`) run each required pass and the fill and marched clamps on the host device under Wine and compare against a CPU reference: small, non-square, volume and 1920 × 1080 fill; keep and mean; place, gather and raise on 1 × 1 to 160 × 90 images; clear_air and clear_march; invalid and oversized images (format and dimension checks), shader compile failures, pipeline and allocation failures and the stats counters. The shared gather (`VICTORY_GATHER_SHARED`, `#ifdef SHARE`) stores to indexed groupshared memory, which vkd3d 1.18 refuses with E5017, so it is off under Wine and not run by the tests; missing-view refusals in `draw.rs` are counted and warned once, and are checked by reading rather than by a device test. Measurements: RAISE compiles in 36.8 ms (43,308 bytes), `CreateComputePipelineState` takes 0.11 ms, all passes and buffers are made in 285 ms, and a 640 × 360 FILL records in 24 µs (340 µs submitted and waited for). The stand-in holds 765 KB of buffers and a 4,096-slot view heap (98 KB). Under Wine the title reached only its account picker with no ambient compile error, so in-game ambient rendering is unconfirmed; details and limits are in [docs/architecture.md](docs/architecture.md#ambient-stand-in).

Large title buffers no longer get whole host copies, and a root view of one no longer promotes it to a whole copy. Buffers below 16 MiB keep a whole copy on first use, as before; larger ones are served by ranges: `shadow::register` keeps only start, length and a range flag, and each range a draw or a view asks for is served by the window table: a 4 MiB cell window of the title's address space, reused while a list or a slot holds it and dropped from the table when the buffer unregisters and nothing else holds it. An ask inside one cell takes that cell's window; an ask that crosses a cell line takes a contiguous span of the cells it touches, or any cached window that already holds it; a cached window under a smaller, unaligned or partly overlapping ask is reused, and a root view takes its cell window or a cached window that holds its cell, so it never copies the buffer whole. A new window supersedes only the cached windows it wholly contains (partly overlapping windows stay cached, so alternating asks reuse them; superseded windows leave the table, and holders keep their bytes until the GPU work that named them is done), and a cell window dropped with nothing holding it goes into a small pool (up to 8 buffers) and is reused for a later window of the same size. `VICTORY_SHADOW_WHOLE=1` restores whole copies for comparison. A `shadow memory:` line once a second reports buffers served by ranges, logical KiB against allocated host KiB, whole copies made, range asks of range-served buffers, windows materialised, window hits reused, invalidated, KiB released, allocation failures, live allocated capacity, window requests and bytes asked, cross-window requests and contiguous spans, cell hits and misses, bytes copied from title memory, active windows cached in the table, and slot buffers reused or pooled; it never calls allocated bytes resident. Measurements on the D3DMetal device under Wine (`measure_shadow_memory`, ignored by default): a representative 4.25 GiB set of 20 large buffers with one small range asked in each (a second in four) materialised 24 cell windows, 96 MiB allocated (2.2% of logical), with no whole copies; the first asks took 19.6 ms in all, a reused window ask 0.058 µs, and unregistering left no window in the table, released 64 MiB and pooled 32 MiB in 8 slot buffers. In a 240 s title run under D3DMetal: 1,098,997 KiB (1.05 GiB) of title buffers registered at the end; the one large buffer (174 MiB) was served by ranges (178,176 KiB), with 0 whole copies of it and 45 small-buffer whole copies in all (24,768 KiB). 36 windows were materialised in all (159,744 KiB: 33 cell windows and 3 spans of 8 MiB), 114,300 window hits were reused, 3 cross-window requests made 3 spans (24,576 KiB) with 2 cell hits and 4 cell misses, 4 windows were invalidated (16,384 KiB), 2 slot buffers were reused (8,192 KiB), 0 KiB pooled at the end and 0 allocation failures. Live shadow buffers peaked at 81 (179,433 KiB allocated, not resident), with 32 windows cached at the end; 0 KiB was released. 114,336 window requests asked 62,178,598 KiB (about 59 GiB) and 8,045,538 KiB (about 7.7 GiB) were copied from title memory on refresh. The title stayed at 30.0-30.6 fps with 13 draws a frame on the startup screen, then moved past it into a scene change (6-12 draws a frame, 15.4-31.5 fps, compute shaders compiled) where the spans appeared; at the end it slowed to 0.3 fps (3,932.8 ms) at 5 draws and 1.4 fps (729.1 ms) at 3 draws while 11 mesh shader pipelines failed to compile under Wine/D3DMetal and were marked no-op, and the 240 s timeout ended the run before a playable world. The window was not viewed: the startup screen and the world-load stages (Prestream) are not confirmed, and the 4.5 GB host-copy baseline is not comparable because the world was not reached. The world-load growth of the earlier diagnostics (host copies 306 MB → 4,469 MB) was not reproduced, because the world scene was not reached; details and limits are in [docs/architecture.md](docs/architecture.md#shadow-memory).

## Live measurements

The title bar shows **VIctory 4 GB** and **Dathi Build v17**. It shows FPS, frame time, submission preparation, GPU wait, readback and draws once per second. The [companion dashboard](https://github.com/Dathinel/victory-4gb/tree/codex/fps20-4gb/tools/monitor) is a separate local page so it does not draw over the game. It can compare two logs, highlight slow intervals, pin a reference, and export a PNG summary or CSV. Monitor v19 compares Dathi v17 with v14 and keeps a separate v17 route view. Earlier v8, v9 and v13 measurements remain in the preset menu. The chart reports a P90 of interval averages. Where individual frame durations are available, a separate strip shows coverage at 50 ms and the P90 and maximum for the selected interval. Choose a matching scene and graphics profile. A dash means the counter was unavailable.

For ordinary play, the Dathi release build reports one-second pulses and summary timings including local memory and frame pacing. Use two PowerShell 7 windows to see the separate monitor. The optional diagnostics build below adds counters for developers. Set `$Game` as above in the first window and start the reader in the second once the log exists.

```powershell
cargo build --release --locked -p victory --features diagnostics
$env:VICTORY_LOG = 'info'
.\scripts\play-4gb.ps1 -Exe $Game -Quality dathi 2> .\victory-session.log
```

```powershell
.\tools\monitor\Watch-VIctory.ps1 -Log .\victory-session.log
```

Use a fresh log filename for each run. If your shell wraps stderr lines, redirect the PowerShell process from a parent shell or capture native stderr directly. The dashboard reads the game log and optionally samples GPU 0 with `nvidia-smi` every two seconds. Use `-NoGpu` to skip hardware sampling. Press Ctrl+C to stop the reader. The dashboard does not change clocks or launch a server. Diagnostic builds add overhead. Rebuild without `--features diagnostics` for normal play.

## Results on 14 December

### Dathi Build v17 · release on the RTX 3050 Laptop

Measured [07b3fb6](https://github.com/Dathinel/victory-4gb/commit/07b3fb6f045c0974d809839366454b9e8db6b922) on 14 December 2026. Series S, medium graphics, the Dathi preset above, a copied save and a previously used cache. The regular release executable ran without frame capture or GPU command profiling. The local reader sampled hardware in parallel. The first interval starts after the underwater lighting program has bound and the initial pipeline queue reports zero pending. Startup time is outside both windows.

| Window | Frames | Seconds | FPS | Interval range | Intervals above 14 FPS | Frames ≤50 ms |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Route, first 30 intervals | 1,743 | 159.62 | 10.92 | 5.95–16.13 | 4/30 | 109/1,743 |
| Stationary boat, next 49 | 4,042 | 252.24 | 16.02 | 14.84–16.77 | 49/49 | 86/4,042 |

The boat took 62.4 ms per frame on average. Preparation averaged 49.4 ms, readback 12.3 ms and queue occupancy 95.6%. Several tasks overlap. The averages include pauses. The examples in [Monitor v19](tools/monitor/README.md) let you inspect the actual intervals. The comparison to the earlier v14 run changes multiple factors, so it cannot establish the effect of one switch.

With captures and diagnostics enabled, the same preset produced 1,908 frames in 157.51 s (12.11 FPS) on the route and 774 in 51.78 s (14.95 FPS) over the next ten intervals. In this run the three water programs showed much less visible tiling after loading than in the earlier capture series. The opening water can still look pale, clothing can resolve late and some character shading is intermittent. The captured run and the longer release run used different cache states.

**Checks** · 441 GPU package tests passed and 39 were ignored. The selected profile suite passed 64 checks on WARP and 64 on the RTX. The selected shader suite passed nine checks in each configuration. The launcher options, regular release executable, diagnostic build, monitor reader and saved views were checked separately. Experimental indirect command packing remains outside this release.

### Monitor v16 · 4 GB memory and frame pacing

The examples below are from two development builds with medium graphics, 1280 × 720 output and 640 × 360 internal rendering. The renderer changes are still under evaluation. The monitor includes the measured summaries and synchronized NVIDIA samples for v14. GPU memory assigned to the process and total device memory have separate labels. With older logs, some of the newer counters will remain empty.

| Run | Scene | Frames | Seconds | FPS | Frames within 50 ms |
| --- | --- | ---: | ---: | ---: | ---: |
| v13 with profiling and A/B changes | Route | 1,789 | 158.28 | 11.30 | 71 |
| v13 with profiling and A/B changes | Stationary boat | 3,951 | 253.54 | 15.58 | 19 |
| v14 release without captures | Route | 1,715 | 159.54 | 10.75 | 68 |
| v14 release without captures | Stationary boat | 3,897 | 252.96 | 15.41 | 36 |

The route uses the first 30 intervals. The boat uses the next 49. On v14 the boat averaged 50.9 ms of submission preparation, including 15.7 ms of copies and 4.3 ms of texture work. The queue was busy for 91.8% of the measured time. All 49 intervals exceeded 14 FPS. None reached 20. The two runs differ in instrumentation and settings. Use matched A/B tests to isolate individual changes.

The checks for Monitor v16 included 27 Node tests, PowerShell sensor failure and recovery, offline HTML, PNG export and seven viewport widths from 320 to 1440 pixels.

### Earlier route measurements

**Machine** · RTX 3050 Laptop GPU with 4 GB VRAM, Ryzen 7 7435HS, 24 GB system memory, Windows 11 Pro. Series S, medium, 1280 × 720 output. The December benchmark used Rust 1.100.0, x86-64-v3 and release builds with diagnostics. No frame generation.

| Build and setting | Presented frames | Seconds | Average FPS | Lowest interval | Intervals above 14 FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| [c4a0f0b](https://github.com/Dathinel/victory-4gb/commit/c4a0f0b1e337c5395af7cb91610e996f4651779e), baseline | 1,605 | 161.65 | 9.93 | 3.07 | 2/30 |
| Same build, GPU fills on | 1,868 | 156.91 | 11.91 | 6.93 | 4/30 |
| [aa03d6a](https://github.com/Dathinel/victory-4gb/commit/aa03d6a6988adaa62828782ed6ba80501ea79fe4), GPU fills on | 1,906 | 157.38 | **12.11** | 5.74 | 8/30 |
| Same build plus texture queue hints | 1,856 | 159.04 | 11.67 | 4.77 | 8/30 |

These runs start at the first report with no pending pipelines after the underwater light shader first binds. Each covers 30 successive reports, roughly five seconds each. FPS equals total presented frames divided by elapsed wall time, including stalls. One pass per setting and changing cache contents limit what can be inferred from the difference between 11.91 and 12.11. A separate local experiment combining texture and decode changes averaged 10.27 FPS and was excluded from the build.

**Stationary boat, next 14 intervals only.** With GPU fills enabled, the new build reached 15.46 FPS over 72.11 s without queue hints and 15.84 FPS over 72.73 s with them. The lowest interval was 14.46 and 14.93 FPS respectively. The combined 44-interval averages were **13.16** and **12.98 FPS**. The higher stationary number does not represent boat travel. The [November measurements](https://github.com/Dathinel/victory-4gb/blob/ed8e707bc8a2deb79486764cab27d293d8fa8967/README.md) used a different setup.

### Dathi Build v9 · live telemetry and A/B results

[2a69da3](https://github.com/Dathinel/victory-4gb/commit/2a69da3bd04e4e352af1a4db9c1e51c753b42127) adds the window readout and the [local dashboard](https://github.com/Dathinel/victory-4gb/tree/codex/fps20-4gb/tools/monitor). The dashboard version identifies the tool. Record the game build separately when comparing captures.

| Window, same medium settings | Frames | Seconds | Average FPS | Lowest interval | Intervals above 14 FPS |
| --- | ---: | ---: | ---: | ---: | ---: |
| Route, first 30 reports | 1,813 | 157.88 | 11.48 | 6.06 | 6/30 |
| Stationary boat, next 30 | 2,357 | 155.20 | 15.19 | 13.78 | 29/30 |
| Both windows | 4,170 | 313.08 | 13.32 | 6.06 | 35/60 |

This run alternated four configurations, using `VICTORY_AB=6,VICTORY_RELAY_EACH,VICTORY_HEAP_SYNC_ON_WAIT`. The stationary stretch is longer than in v8. Compare the first 30 reports separately. **No interval reached 20 FPS.** The slowest route interval had 49% queue occupancy and 62.5 ms per frame with no VIctory work queued. Queue occupancy and total GPU utilization are different counters.

The first switch lets the CPU observe the first ready signal before processing later readbacks. The second can wake the descriptor worker during a read wait. Both default to off. Across six complete stationary cycles, excluding the first second of each phase, the control averaged approximately 15.21 FPS, the first switch 15.23, the second 15.17, and both 15.37. These estimates weight the rounded phase times by frame count. Both switches together beat the control in only three of six cycles. There is no demonstrated sustained speedup.

A separate command timing pass on `aa03d6a` with `VICTORY_GPU_TIMING=batch` and `VICTORY_TIMER_LOG=1` measured 51.03 ms per frame across GPU commands in ten stationary reports. Indirect commands took 27.16 ms and dispatch took 19.01 ms. The instrumentation itself slows the run. These timings describe where GPU work goes, and cannot predict a frame rate if a pass is changed.

**Verification** · 423 GPU crate tests passed, plus one separately selected GPU test. The v9 monitor passed 12 Node tests. The Windows title, NVIDIA reader, offline HTML and PNG export were checked locally. Neither the diagnostic build nor the dashboard is required for the regular title bar.

## Changes and limitations

- **30 Dec** · Part 5: large title buffers are served by demand-driven 4 MiB cell windows. A range inside one cell takes that cell's window; a range across a cell line takes a contiguous span of the cells it touches; unaligned and partial asks reuse the smallest cached window that holds them. Root views (asks without a length) stay in their 4 MiB cell or an existing window over it and never copy the buffer whole. A new window supersedes only the cached windows it wholly contains; two spans that share a cell stay cached beside each other. Every window names its parent buffer and unregistering it removes its windows; a cell window dropped with nothing holding it goes into a slot pool (up to 8 buffers) and is reused. The `shadow memory:` line adds window requests and bytes asked, cross-window requests, spans and their KiB, cell hits and misses, KiB copied from title memory, active windows cached, slot buffers reused and pooled KiB. Tests cover root views, unaligned and partial asks, cross-line reads and writes, parent ownership and destruction, reuse without eviction churn, slot reuse and the stats line (51 shadow tests pass under Wine). `measure_shadow_memory` on the D3DMetal device: the 4.25 GiB set materialised 24 windows (96 MiB, 2.2% of logical), all first asks in 19.6 ms, a reused ask in 0.058 µs, 0 whole copies, 32 MiB pooled in 8 slot buffers after unregister. In a 240 s Wine run the title stayed at 30 fps on the startup screen and then moved into a scene change at 15-31 fps, where 3 cross-window spans appeared; live shadow memory peaked at 179,433 KiB (81 buffers, 32 windows cached) for 1.05 GiB of registered title buffers, the 174 MiB buffer was never copied whole, 0 allocations failed, and 4 windows were invalidated and 2 slot buffers reused. The run ended at 0.3-1.4 fps while mesh shader pipelines failed to compile under Wine, before a playable world, so world loading (Prestream) and root views ending at the cell boundary stay unverified in gameplay. Version 0.4.0. Details in [docs/architecture.md](docs/architecture.md#shadow-memory) and [CHANGELOG.md](CHANGELOG.md).
- **30 Dec** · Part 4: large title buffers (16 MiB and more) are no longer copied whole to the host. Each range asked is served by a window of the title's address space from the existing window table (4 MiB cells; `VICTORY_WINDOW_KB` sets a finer grid), reused while a list or a slot holds it and taken out of the table when its buffer unregisters; small buffers keep whole copies. `shadow::stats` logs a one-second `shadow memory:` line that separates logical sizes from allocated host capacity and counts whole copies, range asks, windows materialised, reused and invalidated, bytes released and allocation failures. Tests cover the small/large split, range reuse, invalid and overflowing ranges, per-buffer unregister and concurrent asks, and a 992 MiB representative set whose ten windows take 40 MiB; `measure_shadow_memory` measures the 4.25 GiB baseline set (96 MiB allocated, 0 whole copies, reused ask 0.060 µs). Under Wine only the account picker was reached, so the title's world-load memory growth is not yet re-measured. Version 0.3.0. Details in [docs/architecture.md](docs/architecture.md#shadow-memory) and [CHANGELOG.md](CHANGELOG.md).
- **30 Dec** · Part 3: the ambient stand-in compiles and runs on Wine again. Root cause of the Wine failure: KEEP called `GetDimensions` on a `RWTexture2D<float3>`, which `vkd3d-shader` 1.18 refuses with E5005; dimensions now come through the root constants and are validated before every texture access. Writes to the cells and points buffers go through `RWByteAddressBuffer` views of the same buffers, because vkd3d 1.18 has no structured-buffer stores and D3DMetal under Wine mis-addresses structured-buffer `InterlockedExchange` (element `i` lands at word `i + i / 4`). Passes are counted apart (`ambient::stats`: compile attempts, compiled shaders, created pipelines, dispatches recorded, refusals by reason), failures log the pass and compiler text, and the log line never counts a recorded dispatch as a GPU completion. Device tests compare every pass with a CPU reference on the host device under Wine, including 1 × 1 to 1920 × 1080 images, volumes, boundary and thread-group cases, invalid images, compile failures and stats. Under Wine the title reached its account picker at 30 fps (13 draws/frame, no ambient compile error); the world scene was not reached, so in-game ambient rendering and world loading remain unverified. Version 0.2.1. Details in [docs/architecture.md](docs/architecture.md#ambient-stand-in) and [CHANGELOG.md](CHANGELOG.md).
- **30 Dec** · ExecuteIndirect has a counted execution path from validation to submission. The signature layout must name one supported argument kind, the bound pipeline must match the kind, and the record range and count buffer must lie in title buffers; records are clamped on the GPU and executed with `ExecuteIndirect` against the clamp's scratch buffer, with barriers between the clamp and the execution and the list's scratch buffer reused between clamps. Each drop is counted with a reason (`signature`, `range`, `pipeline`, `clamp`, `prepare`, `other`) and logged once per signature; a one-second `indirect executions:` line reports requests, validated executions, clamped records, executions by path, submitted draws and dispatches, drops and clamp shader failures, never counting submission as GPU completion. New tests on the host device cover count-buffer bounds, sequential records at different offsets, empty and split batches, and creation and caching of the four command-signature kinds (with an unknown kind refused); the existing batch, window and wide-dispatch tests pass under Wine on D3DMetal again (test workers now use structured-buffer atomics in fixed words and build their root signatures in code, because vkd3d-shader has no `Interlocked*` on `RWByteAddressBuffer` and embeds no `[RootSignature]`). Measurements: 256 single-record dispatches cost 4.81 ms one clamp each and 2.38 ms batched; 2,355 dispatches cost 9.11 ms one clamp each and 3.02 ms in batches of 48. Under Wine the title reached its account picker at 30 fps with `indirect=0`; the world scene was not reached, so in-game indirect rendering is still unconfirmed.
- **30 Dec** · The ExecuteIndirect argument-clamp shaders no longer store to indexed groupshared memory or through structured buffers, which Wine's shader compiler rejects with E5017. Both clamps compile with the system compiler again (vkd3d-shader 1.18 under Wine). A failed clamp now logs the shader, stage, variant, compiler text, retry and fallback. Tests check the shader model, the bound registers and the old E5017 pattern. Both clamps ran on the host device in the crate tests (`host_clamp_bounds_records_in_lane_order` and `host_batch_clamp_bounds_jobs_in_lane_order` pass under Wine on D3DMetal); in-game indirect execution is not yet validated.
- **14 Dec** · Added the Dathi profile with async submission, shared ambient gathering, packed illumination copies, bounded texture cleanup, guarded water initialization and a matching decal relocation scan. Monitor v19 shows measured memory overruns, optional command grouping counters and a separate route example.
- **14 Dec** · Updated the local dashboard with frame pacing, indirect and compute counts, texture pressure, GPU queue timing and synchronized NVIDIA readings. The PNG report includes the selected scene and a 50 ms coverage strip.
- **14 Dec** · Added a local performance monitor and separated intentionally excluded pipelines from those still being compiled. The title and monitor changes live in `codex/fps20-4gb`.
- **14 Dec** · [aa03d6a](https://github.com/Dathinel/victory-4gb/commit/aa03d6a6988adaa62828782ed6ba80501ea79fe4) reuses page coverage, tracks pending texture readbacks and adds `VICTORY_TABLED_BITS=1` to bypass the queue lock on known-empty slots. It remains off by default.
- **14 Dec** · [c4a0f0b](https://github.com/Dathinel/victory-4gb/commit/c4a0f0b1e337c5395af7cb91610e996f4651779e) merges overlapping readbacks in place and indexes larger batches.
- **4 Dec** · [Launcher tuning](https://github.com/Dathinel/victory-4gb/pull/66) enabled the page guard work and reserved 1 GiB for render targets.
- **November** · [Water lighting](https://github.com/Dathinel/victory-4gb/pull/39) and [ray tracing work selection](https://github.com/Dathinel/victory-4gb/pull/37) established the visual baseline.

Faces can still render black, some materials arrive late, and interior lighting is incomplete. The 4 GB profile omits rays that cannot be resolved on this path. Dathi v17 translates the previously failing decal relocation program on the tested Wave32 path. This does not establish complete compatibility with every title shader. Loading and scene changes can cause long stalls. Some distant shoreline reflections have rectangular edges. Character clothing and tattoos can also show the wrong material during a scene change.

## Running main

In a checkout of `main`, use its own launcher. Its `-Scale` argument and its diagnostics build differ from the 4 GB launcher.

```powershell
cargo build --locked --profile diag -p victory --features diagnostics
.\scripts\play-4gb.ps1 -Exe 'D:\Games\MyDump\game_scarlett_master.exe' -Build diag -Scale 0.5
```

## Contributing

Report your commit, GPU and VRAM, driver, output size, scaling, cache state, scene, timing window and visible regressions. Compare matched routes and disclose dropped work. Keep the original authors and source links when porting changes. Share text and numerical results only. Keep game files, captures, dumps, private logs and keys out of issues and commits.

## Credits and license

[Marvisak and the VIctory contributors](https://github.com/Marvisak/VIctory) built the loader, runtime, Direct3D 12 backend and shader recompiler. The two development lines retain separate histories.

- `main` builds on [fxceless/victory-fork](https://github.com/fxceless/victory-fork) (hyphennn), whose [README](https://github.com/Dathinel/victory-4gb/blob/ed8e707bc8a2deb79486764cab27d293d8fa8967/README.fxceless.md) is archived here. Contributors include Kyle Soderlund (#1081, #798), sedzz (#1002, #592, #156, including a commit by ryotdev), Massive-Adrian (#799), Garu667 (#1261) and LeonardoS11 (#1260). UwUCammie's skin-bake texture uploads (#1264) also reached `coolfox-4gb`.
- codec-d/CGBJ built `cool_fox` and its GPU residency system. `coolfox-4gb` includes [DoubleGhosty's continuation](https://github.com/DoubleGhosty/cool_fox) and miaohaixiang1-netizen's NaN and mip controls. [AvatarManz](https://github.com/avatarmanz/VIctory-7900XTX) contributed threaded recording, renderer ports and scaling, with resolution patches from [ZigZagBoi1](https://github.com/ZigZagBoi1/ScarlettPort). [trustno1-coder](https://github.com/trustno1-coder/VIctory-NVIDIA) identified the ray-tracing passes behind the haze.
- [DexNom](https://github.com/DexNom/VIctory) worked on shaders, ray tracing and sparse textures. [Belobug](https://github.com/Belobug/VIctory-Belobug-AMD) contributed lighting and blending fixes, with pipeline work including romainhedouin. [myokex](https://github.com/myokex/victory-amd), Spexivus, joroyt and tightfall improved page guards. Joshua Odom corrected kernel reads. Geckomacabre and cxy0072019-sketch contributed texture readback. HLVM04, atmacafuat and tippythetaidum provided measurements and corrections. Thanks also to [FQY55kai](https://github.com/FQY55kai/ZJOU-VICTORY).

[Dathinel](https://github.com/Dathinel) integrated and tested the 4 GB profiles with [Claude Code](https://claude.com/claude-code) and [Codex](https://openai.com/codex/). On `codex/watch-ranges-4gb`, [`c4a0f0b`](https://github.com/Dathinel/victory-4gb/commit/c4a0f0b1e337c5395af7cb91610e996f4651779e) merges readback ranges. [`aa03d6a`](https://github.com/Dathinel/victory-4gb/commit/aa03d6a6988adaa62828782ed6ba80501ea79fe4) adapts page lookup ideas from Larp's [eyyun](https://github.com/larpcity/larp/commit/56e8ad001364c9a73f36d90db61b56c558f78ed6) and [talfour](https://github.com/larpcity/larp/commit/7d96eac33d2390e20879d9e961f6e989e25ab0ab) and the optional texture queue check from [ImTaneax](https://github.com/ImTaneax/VIctory-RTX3050-4gb/commit/de30f88687931d1d4b3c9e72d96b26e5312b513e).

The v9 relay option draws on Claude Code’s local m-relay experiment. Codex implemented and tested the instrumentation, opt-in scheduling changes and dashboard for Dathinel.

The v17 decal relocation uses Larp’s [two-pass scan](https://github.com/larpcity/larp/blob/4ec3d53cbb2ec47d6d3f2355ddca75974d89bc05/crates/larp-shader/src/emit/by_hash/defrag_scan.rs). The water changes draw on [gamingwithhomie’s Darner port](https://github.com/larpcity/larp/commit/9a42871533c9a9e5968b8291e183c830f7e07cd5), [vanya890’s idle-lane checks](https://github.com/larpcity/larp/commit/5abfcb0cc0d32b9e10d3b7e0a999194d9fdddccd) and [crbns / victory-tapin](https://github.com/crbns/victory-tapin/commit/56871bcddfb6d8daba96de297109066f18c75312). Claude Code’s earlier local buffer tests guided the 1 MiB threshold. Dathinel and Codex integrated the 4 GB profile, validation and telemetry.

The code uses [GPL-3.0-or-later](LICENSE). The [asset policy](https://github.com/Dathinel/victory-4gb/blob/aa03d6a6988adaa62828782ed6ba80501ea79fe4/docs/asset-policy.md) excludes `crates/victory-formats/src/bcpack-tables.bin` from that license. Upstream consulted [ivall's XCL](https://github.com/ivall/xcl) (GPL-2.0-only) for behavior only. No XCL code is included.

Original READMEs with full credits and upstream links are preserved at [`main` · `ed8e707`](https://github.com/Dathinel/victory-4gb/blob/ed8e707bc8a2deb79486764cab27d293d8fa8967/README.md) and [`coolfox-4gb` · `fcf6ab3`](https://github.com/Dathinel/victory-4gb/blob/fcf6ab3074e84152277c7d8b1b8f6be21b0ba47a/README.md).
