# Changelog

Notable changes to this tree. Versions follow semantic versioning; the
workspace version is the version of `victory.exe`. Each milestone produces a
semantic-versioned GitHub release with build artifacts.

## [0.4.0] — 2026-12-30 — Part 5: 4 MiB Windowed Shadow Memory

Version 0.3.0 is the previous tag; this tree has no v0.6.x line. Large title
buffers are now served by demand-driven 4 MiB cell windows with bounded root
views, covering reuse and a slot pool, a backward compatible change with an
opt-out switch, so the minor component increases.

### Changed

- `victory-gpu/src/shadow.rs`: the window is a fixed 4 MiB cell of the grid
  (`WINDOW`; `VICTORY_WINDOW_KB` cuts sized asks to 64 KiB–4 MiB). An ask
  inside one cell takes that cell's window; an ask that crosses a cell line
  takes one contiguous span over the cells it touches (`len > grid`), or a
  cached window that already holds it. Unaligned and partial asks reuse the
  cell window that holds them (`covering`: the smallest cached window that
  holds the whole ask, up to 256 keys behind the ask; a root view takes its
  cell window when cached, else a cached window that holds its cell).
- Root views (asks without a length, `len <= 1`) stay inside their 4 MiB
  cell or an existing window over it: a range-served buffer is never
  promoted to a whole copy for them.
  The promotion path (`decide(..., whole)`, `stats::unrange_buffer`) is gone;
  `decide` takes `(key, entry)` and `Entry.windows` stays true for the
  buffer's life. `VICTORY_WINDOW_TAILS=1` still allows a tail inside a cell.
- A new window supersedes the cached windows it wholly contains (`admit`):
  they leave the table, are marked invalidated and are `host::retire`d
  (holders keep their bytes until the submission watermark passes). A
  cached window the new one only partly overlaps stays cached (two spans
  sharing a cell, or a finer-grid window inside a span), so alternating
  asks reuse their windows instead of evicting and rematerialising them;
  partly overlapping windows duplicate their shared bytes while both live.
- Every window names its parent title buffer (`Shadow.parent`: resource,
  buffer start). `unregister` calls `forget_windows(resource, start, end)`,
  which removes that buffer's windows and any window made outside a buffer
  that overlaps the range; a new buffer at the same address never gets a
  freed buffer's window.
- `Shadow::Drop` no longer releases a cell window's host buffer when nothing
  holds it if the slot pool has room: it is pooled instead and the live
  allocated gauge drops while `stats::released` is not counted until the pool
  drops it (`slot_pool_clear` in tests).

### Added

- Slot pool (`SLOT_POOL`, `SLOT_POOL_BYTES`, at most `SLOT_POOL_MOST = 8`
  buffers): a pooled host buffer of the same size is reused for a new window
  before `host.shared_buffer` is called (`slot_pool_take`), counted as
  `slots_reused`/`slot_bytes`. `Shadow::new` adds the pooled capacity back to
  the live allocated gauge.
- Window metadata and test accessors: `Shadow.parent`, `Shadow.capacity`,
  `Shadow.id`, `asked` valid/asked range, `used` last use, the existing
  GPU-state and lifetime fields (`pending`, `flights`, `before`, card side,
  `Arc` count, `host::references`) and `invalidated`.
- `shadow::stats` Part 5 counters: `window_asks`, `asked_bytes`,
  `cross_window`, `spans`, `span_bytes`, `cell_hits`, `cell_misses`,
  `copied_bytes` (bytes copied from title memory on refresh) and
  `slots_reused`, `slot_bytes`, `pooled`, `pooled_bytes`, and the live gauge
  `active_windows` (windows cached in the table now; `take()` also reads the
  pool once for `pooled`/`pooled_bytes`). The once-a-second `shadow memory:`
  line appends: requests asked (KiB), cross-window requests (spans, KiB
  contiguous), cell hits, cell misses, KiB copied from title memory, active
  windows cached in the table, slot buffers reused (KiB), pooled KiB and
  buffers. `Stats::any` includes the new counters. `copied_bytes` counts
  copies through `Shadow::copy` (the host refresh path); the opt-in
  card-window fetch paths are not counted.
- Tests (`shadow::shadow_memory_tests`): `root_views_stay_in_their_cell_and_never_copy_the_buffer_whole` (replaces the promotion test),
  `unaligned_and_partial_window_requests_reuse_the_cell_window`,
  `cross_window_requests_use_each_cell_and_reuse_their_span`,
  `writes_across_a_window_line_reach_title_memory_and_reads_see_them`,
  `windows_belong_to_their_buffer_and_destroy_with_it`,
  `released_cell_windows_are_reused_from_the_slot_pool`,
  `root_views_and_spans_reuse_each_other_instead_of_evicting`; updated the
  whole-copy view expectations and `measure_shadow_memory` output. The 51
  non-ignored `shadow::` tests pass under Wine on D3DMetal (2 ignored).
  `peek` uses the 4 MiB grid for root asks and falls back to covering, so it
  finds the window `find` would reuse.

### Measurements (D3DMetal device under Wine)

- `host.shared_buffer` allocation + map, mean of five: 64 KiB 464 µs, 1 MiB
339 µs, 4 MiB 1,224 µs, 16 MiB 908 µs, 64 MiB 2,464 µs.
- Representative 4.25 GiB set (20 buffers, 4,456,448 KiB logical), one 64 KiB
range asked in each and a second in four: 24 cell windows materialised
(98,304 KiB allocated, 2.2% of logical), 0 whole copies, all 24 first asks in
19.6 ms, a reused window ask 0.058 µs; 2,024 range asks and 2,000 reused
window asks counted; after unregister 0 windows in the table, 24 invalidated
(98,304 KiB); after drop and `retire_all`: 0 KiB live, 65,536 KiB released,
32,768 KiB pooled in 8 slot buffers; 0 KiB copied from title memory (the asks
copy nothing until a refresh).
- Wine under D3DMetal, title run of 240 s: 1,098,997 KiB (1.05 GiB) of title buffers registered at the end; the one large buffer (174 MiB) was served by ranges (178,176 KiB), with 0 whole copies of it and 45 small-buffer whole copies in all (24,768 KiB). 36 windows were materialised in all (159,744 KiB: 33 cell windows and 3 spans of 8 MiB), 114,300 window hits were reused, 3 cross-window requests made 3 spans (24,576 KiB) with 2 cell hits and 4 cell misses, 4 windows were invalidated (16,384 KiB), 2 slot buffers were reused (8,192 KiB), 0 KiB pooled at the end and 0 allocation failures. Live shadow buffers peaked at 81 (179,433 KiB allocated, not resident), with 32 windows cached at the end; 0 KiB was released. 114,336 window requests asked 62,178,598 KiB (about 59 GiB) and 8,045,538 KiB (about 7.7 GiB) were copied from title memory on refresh. The title stayed at 30.0-30.6 fps with 13 draws a frame on the startup screen, then moved past it into a scene change (6-12 draws a frame, 15.4-31.5 fps, compute shaders compiled) where the spans appeared; at the end it slowed to 0.3 fps (3,932.8 ms) at 5 draws and 1.4 fps (729.1 ms) at 3 draws while 11 mesh shader pipelines failed to compile under Wine/D3DMetal and were marked no-op, and the 240 s timeout ended the run before a playable world. The window was not viewed: the startup screen and the world-load stages (Prestream) are not confirmed, and the 4.5 GB host-copy baseline is not comparable because the world was not reached.

### Limits

- The 4.25 GiB set is synthetic (its addresses are not backed by title memory
and it does not refresh), and the GTA VI world scene was not reached in the
Wine run: the world-load baselines (host copies 306 MB → 4,469 MB, card
memory 1,752 MB → 6,201 MB, the Metal `required > max` warning, the Prestream
stage) were not re-measured in-game.
- A span duplicates the touched cells' bytes while it is alive (wholly
contained cell windows leave the table; holders keep theirs until retired),
and two partly overlapping windows (two spans sharing a cell) duplicate their
shared cell while both are cached. Covering reuse scans at most 256 keys
behind the ask. The slot pool keeps at most 8 buffers (32 MiB for 4 MiB
cells). A root view's descriptor ends at its window's end (the 4 MiB cell
boundary, or an existing spanning window); a title shader that read or wrote
past that boundary through one root view would now read zero or lose writes.
The startup screen reached under Wine did not exercise this, nor cross-window
asks or invalidation (0 of each in the run), so it is unverified in gameplay.
- One small range allocates a 4 MiB cell window; only the pages read are
copied. Per-view `exact` copies are unchanged; card-side copies of windows
stay opt-in (`VICTORY_CARD_WINDOWS_MB`, `VICTORY_WINDOWS_BAR_MB`).
- No adaptive memory-pressure policy (Part 6), command-list splitting, crash
recovery or unified GPU diagnostics is added. No resident-memory measurement
is made or claimed; the line reports allocated host capacity.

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
