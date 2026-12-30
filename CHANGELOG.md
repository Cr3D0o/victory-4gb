# Changelog

Notable changes to this tree. Versions follow semantic versioning; the
workspace version is the version of `victory.exe`. Each milestone produces a
semantic-versioned GitHub release with build artifacts.

## [0.3.0] — 2026-12-30 — Part 4: Shadow Memory Architecture

Version 0.2.1 is the previous tag; this tree has no v0.6.x line. Large title
buffers are now served by ranges instead of whole host copies, a backward
compatible change with an opt-out switch, so the minor component increases.

### Changed

- `victory-gpu/src/shadow.rs`: `decide()` no longer makes a whole host copy
  (`host.shared_buffer(size)`) for a title buffer of 16 MiB or more. It marks
  the buffer as range-served (`Entry::windows`) and answers each ask through
  the existing window table (`loose`, 4 MiB cells; `VICTORY_WINDOW_KB` for a
  finer grid), reused while a list or a slot holds it. Buffers below 16 MiB
  keep whole copies; `crate::inplace` still opens memory in place;
  `VICTORY_SHADOW_WHOLE=1` restores the old whole-copy behaviour for large
  buffers.
- A root view (an ask without a length, `len <= 1`) reads to its buffer's
  end: a range-served buffer asked that way is promoted to one whole copy
  (`decide(..., whole = true)`, `stats::unrange_buffer`) and its windows
  leave the table. The promotion is skipped while memory is short or the
  card is over its target (`deny_whole_buffers`); the buffer then keeps its
  tail window. The Wine title run showed a 174 MiB buffer asked through root
  views made two tail windows of 180 MiB at once and another per new address
  (six times the buffer).
- `unregister` takes the buffer's windows out of the table at once; holders
  (lists, slots) keep their bytes until the submission watermark passes
  (`host::retire`). Idle windows still go through `let_go_idle`.
- Window asks validate ranges: empty or inverted ranges and ranges whose
  rounded end would pass the top of the address space return `None`; a
  debug assertion checks that every window handed out holds its ask.

### Added

- `shadow::stats`: a once-a-second `shadow memory:` line from
  `host::Meter::frame` that keeps logical sizes and allocated host capacity
  apart (never called resident): title buffers newly served by ranges,
  logical KiB served by ranges of KiB registered, whole copies made and KiB
  allocated, range asks of range-served buffers, windows materialised,
  window hits reused, invalidated and KiB, KiB released, allocation
  failures, and live shadow buffers with allocated KiB.
- Tests (`shadow::shadow_memory_tests` and `whole_copy_tests`): window
  alignment and coverage, refused bad ranges, small whole copies against
  large range windows, reuse, byte-for-byte refresh of a window from title
  memory, root-view promotion, per-buffer unregister (with concurrent
  asks), a 992 MiB representative set whose ten windows take 40 MiB, and the
  stats line format. `measure_shadow_memory` (ignored by default) measures
  allocation cost by size and the 4.25 GiB baseline set.

### Measurements (D3DMetal device under Wine)

- `host.shared_buffer` allocation + map, mean of five: 64 KiB 476 µs, 1 MiB
  503 µs, 4 MiB 730 µs, 16 MiB 1,060 µs, 64 MiB 2,832 µs. This justifies the
  16 MiB threshold: a small whole copy costs about one window allocation,
  while a 16 MiB buffer is four windows and its whole copy is one allocation
  and one offset space.
- Representative 4.25 GiB set (20 buffers, 4,456,448 KiB logical), one 64 KiB
  range asked in each and a second in four: 24 windows materialised
  (98,304 KiB allocated, 2.2% of logical), 0 whole copies, 24 first asks in
  20.3 ms in all, reused window ask 0.060 µs; after unregister 0 windows in
  the table, 24 invalidated, 98,304 KiB released, 0 KiB allocated afterwards.
- Wine under D3DMetal, title run of 240 s to its account picker (21–30 fps,
  1.0 GiB of title buffers registered): the one large buffer (174 MiB) is
  asked through root views and copied whole once (178,176 KiB); live shadow
  buffers stay at 2 (182,272 KiB allocated), 0 allocation failures, and
  window asks are reused hundreds of times a second. A build without the
  root-view promotion reached 16 live copies and 1,216,512 KiB in the first
  40 s of the same startup (tail windows of that buffer).

### Limits

- The 4.25 GiB set is synthetic (no title memory is read) and stands for the
  earlier 4,469 MB whole-copy baseline, which was not re-measured in-game:
  the world scene was not reached.
- Root views into range-served buffers promote the buffer to one whole copy;
  bounding root-view reads to 4 MiB windows is Part 5's work and builds on
  these windows.
- One small range allocates a 4 MiB window; only the pages read are copied.
- Per-view `exact` copies are unchanged; card-side copies of windows stay
  opt-in (`VICTORY_CARD_WINDOWS_MB`, `VICTORY_WINDOWS_BAR_MB`).
- No resident-memory measurement is made or claimed; the line reports
  allocated host capacity.

## [0.2.1] — 2026-12-30 — Part 3: Ambient Shader Recovery

Version 0.2.0 is the previous tag; this tree has no v0.6.x line. This part
restores intended behaviour without changing interfaces, so the patch
component increases.

### Fixed

- Ambient stand-in on Wine (`crates/victory-gpu/src/ambient.rs`). Root cause
  of the compile failure: the KEEP pass called `GetDimensions` on a
  `RWTexture2D<float3>`, which `vkd3d-shader` 1.18 refuses with `E5005:
  Method 'GetDimensions' is not defined on type 'RWTexture2D<float3>'`.
  Image sizes now arrive through the root constants (`Set`: `width`,
  `height`, `slices`); the host validates dimensions, format, flags and
  views before a pass records work, and the shader clamps texel reads.
- Cells and points writes. `vkd3d-shader` 1.18 does not implement stores to
  structured buffers and has no `Load` on `RWByteAddressBuffer`. On D3DMetal
  under Wine, `InterlockedExchange` on a structured buffer addresses element
  `i` at word `i + i / 4` (the scalar coordinate's y component is read as a
  byte offset). Typed `RWBuffer<T>` shaders overflow D3DMetal's pipeline
  compiler stack. The shader now reads through structured views (u1, u2) and
  writes through `RWByteAddressBuffer` views of the same buffers (u3, u4)
  with `Store`; the root signature adds root UAVs 3 and 4 and the host binds
  the same buffers to them.
- Fill and march validation now uses `fill_ok` and `march_ok` directly.

### Added

- `ambient::stats`: counters for compile attempts, compiled shaders, compile
  failures, created pipelines, pipeline failures, dispatches recorded in
  lists, and refusals by reason (`compile`, `pipeline`, `root`, `allocation`,
  `missing view`, `dimensions`, `format`, `other`); one line a second from
  `host::Meter::frame` while anything happened. A recorded dispatch is never
  counted as a GPU completion.
- Compiler text and the failing pass are logged on compile and pipeline
  failures; validation refusals log once with their reason.
- Device tests (`ambient::device`, need a D3D12 host device): old
  GetDimensions shader refused with E5005; fill against a CPU reference on
  small, non-square, volume and 1920 × 1080 images; keep and mean against a
  reference (including the slow mean's read-modify-write); place, gather and
  raise on 1 × 1 to 160 × 90 images with non-zero light; clear_air and
  clear_march against a reference; invalid and oversized images, wrong
  formats, pipeline and allocation failures, compile failures and stats
  stages (`draw.rs` missing-view refusals are counted and warned once, with
  no device test; the `VICTORY_GATHER_SHARED` path uses indexed groupshared
  stores that vkd3d 1.18 refuses with E5017 and is off under Wine).
- `measure_ambient_costs` (ignored by default): compile, root signature,
  pipeline state, buffer allocation, recording and submit+wait times and GPU
  memory.

### Compatibility

- Validated with `vkd3d-shader` 1.18 under Wine (`target/wine-cx`, Apple
  D3DMetal, Apple M3 host) through `D3DCompile` (`d3dcompiler_47`), shader
  model `cs_5_1`. Microsoft's `d3dcompiler_47` accepts the same shader.

### Measurements (D3DMetal device under Wine)

- Compile RAISE (`cs_5_1`): 36.8 ms, 43,308 bytes.
- Root signature: 0.13 ms. `CreateComputePipelineState`: 0.11 ms.
- `make` of all passes, root signature and both buffers: 285 ms.
- `uav_buffer(73,744)`: 0.23 ms.
- FILL 640 × 360: 24 µs recorded in a list, 340 µs submitted and waited for.
- Memory: cells 73,744 B, points 691,200 B, 4,096 descriptor slots of 24 B.

### Limits

- Production has no GPU-completion or GPU-failure counter; dispatch counts
  mean recorded in a list.
- GTA VI under Wine reached only the account picker (30 fps, 13 draws a
  frame) with no ambient compile error and no ambient dispatch. In-game
  ambient rendering and world loading are not verified.

## Before 0.2.1 (same 0.2.0 branch)

- ExecuteIndirect counted execution path: signature/range/pipeline checks,
  GPU argument clamps, `indirect::stats`, one-second log line, device tests
  and measurements (Part 2).
- Argument-clamp shaders avoid indexed `groupshared` stores and structured
  buffer stores, which `vkd3d-shader` 1.18 rejects with E5017 (Part 1).
