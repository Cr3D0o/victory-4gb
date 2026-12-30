# Architecture

```
 user's files (outside repo)             VIctory
 ───────────────────────────             ─────────────────────────────────────────
 game assets ──────────────────────────► victory-pipeline + victory-game
                                         (victory-formats, victory-shader)
                                                    │
                                                    ▼
                                         cache_dir: converted data
                                                    │
 game executable ─► victory-loader ────► title code (native x86-64)
                    prepare, map, bind      │ imports
                                            ▼
                                         victory-hle ── host Windows (shared APIs)
                                            │ D3D12.X
                                            ▼
                                         victory-gpu ─► host D3D12
                                            │ shaders at pipeline creation
                                            ▼
                                         victory-shader ◄─► cache_dir
```

Shaders are translated when the title creates a pipeline, from the bytes it
passes, wherever it loaded them from (executable, archive, memory).
Converting them ahead of time from files is only a warm-up.

## Crates

| Crate | Role |
|-------|------|
| `victory-core` | config, asset-policy guard, logging |
| `victory-pe` | read-only PE32+ and import-library analysis |
| `victory-loader` | prepare, map, bind and start the title image |
| `victory-hle` | console API implementations, host pass-through policy |
| `victory-gpu` | D3D12.X objects, command lists and GPU memory → host D3D12 |
| `victory-shader` | Xbox shader containers → host shaders |
| `victory-formats` | the GPU's texture layouts (sizes, tiling, detiling), BCPack, audio codecs |
| `victory-pipeline` | converter trait, content-addressed cache |
| `victory-game` | the title-specific formats, build identities, hooks |
| `apps/victory` | command-line front end |
| `xtask` | asset-policy check, git hooks |
| `tests/fixtures/hle-probe` | a stand-in "title" (our own code) for loader tests |

Everything except `victory-game` is platform-level and can be tested with
any Xbox Series title.

## Import resolution

For every `dll!function` the title imports, in order:

1. our implementation in `victory-hle::modules` (always wins);
2. the host's own function, if `HostPolicy` allows that DLL;
3. an export of a DLL the title ships beside its executable, mapped like
   the executable (only DLLs neither of the above serves);
4. a generated stub that names the import when called (`--unimplemented
   trap` breaks into the debugger and aborts; `zero` logs once and returns 0).

`LoadLibrary*` of a console-only DLL we implement (e.g. `xgameruntime.dll`)
returns a pseudo handle; `GetProcAddress` on it finds our functions.
`LoadLibrary*` of a title DLL returns its mapped image, mapping it first if
nothing imports it. By name, as by import, a title gets only host DLLs
`HostPolicy` passes through, and `GetProcAddress` on one returns our
override where import binding would.
`QueryApiImpl` hands out our runtime objects by provider and interface id
(`victory-hle::modules::xgameruntime` lists the areas); online areas answer
as an offline console. Game saves are files under `VICTORY_DATA_DIR`.

Title storage is a drive on the console, and titles build paths on that.
`victory-hle::modules::files` binds every path-taking title import
(kernel32 and the C/C++ runtime) and rewrites paths on a virtual drive to
the host folder behind it; persistent local storage is one such drive over
a folder under `VICTORY_DATA_DIR`. Other paths reach the host unchanged.

An exe's code reaches its static TLS as slot 0; mapped as a DLL it gets
another slot, so the loader redirects those loads (`victory-loader::tls`).
`victory run --execute` installs a crash reporter that names faults as
`module+rva` and unwinds the faulting thread's stack
(`victory-loader::crash`).

`victory census` shows this classification without running anything (it
does not map title DLLs; `victory run` without `--execute` does).

## Shadow memory

Title buffers are title memory, which the host GPU cannot read. `victory_gpu::shadow`
gives the GPU a shadow of each title buffer a draw uses: either a whole host
copy or a range of one (a window), materialised on demand.

Small buffers (below `LARGE`, 16 MiB) get one persistent host buffer of their
size on first use, as before. Large buffers are not copied whole: `register`
keeps only their metadata (start, length, whether ranges serve them) and
`decide` marks a large buffer as range-served for its whole life. The grid is
4 MiB (`WINDOW`; `VICTORY_WINDOW_KB` can cut sized asks to 64 KiB–4 MiB).
Each ask (`find`, `find_view`, `find_any`) is answered by the window table
(`LOOSE`, `loose_in`), one host buffer per 4 MiB cell of the title's address
space or a span over the cells an ask crosses, shared by every ask inside it
and reused while a list or a slot holds it. `crate::inplace` still opens
title memory in place where it can (no copy at all). `VICTORY_SHADOW_WHOLE=1`
restores whole copies for large buffers (comparison and fallback only).

Part 5 defines the windows:

- a cell window is 4 MiB aligned on the title's address space (the 4 MiB grid;
  a sized ask may use a finer grid with `VICTORY_WINDOW_KB`, root views stay
  on 4 MiB cells). A range inside one cell is served by that cell's window;
- a request that crosses a window line (a cell boundary) is served by each
  cell it touches, or, when no cached window holds it, by one contiguous span
  of the touched cells (`len > grid`): a temporary contiguous representation
  for one GPU view that needs one address. A span is counted as a cross-window
  ask (`cross_window`, `spans`, `span_bytes`) and each touched cell is counted
  as a hit (a cached window already holds it) or a miss;
- a cached window that already holds the whole ask is reused for it
  (`covering`, the smallest such window). This covers unaligned asks, partial
  overlaps and a cell window under a smaller ask. A root view takes its cell
  window when cached, else a cached window that holds its cell (a span); it
  never makes a new window over a cached one. At most 256 keys behind the ask
  are scanned;
- a new window supersedes the cached windows it wholly contains (a cell
  window under a new span): they leave the table, are marked invalidated
  (`Shadow::invalidated`) and are counted (`stats::invalidated`); holders keep
  their bytes alive until the submission watermark passes (`host::retire`). A
  cached window the new one only partly overlaps stays cached: two spans that
  share a cell, or a finer-grid window inside a span, do not evict each other,
  so alternating asks reuse them instead of allocating and copying a window
  every time. Windows that only partly overlap duplicate their shared bytes
  while both are cached;
- root views (asks without a length, `len <= 1`) stay inside the ask's 4 MiB
  cell or a cached window that holds it: a large title buffer is never copied
  whole for them. The Wine title run showed why: its 174 MiB buffer asked
  through root views made two tail windows of 180 MiB at once and another per
  new address. With `VICTORY_WINDOW_TAILS=1` a root view may take a tail inside
  its cell. The root view's descriptor ends at its window's end (the cell
  boundary, unless an existing span covers the cell), so a title shader that
  read past the cell through one root view would now read zero or lose writes;
  the startup-screen run cannot check that;
- every window names its parent title buffer (`Shadow::parent`: resource and
  buffer start). Unregistering that buffer takes its windows out of the
  table at once (`forget_windows`), and windows made outside any buffer that
  overlap the range go too; a later buffer at the same addresses makes fresh
  windows and cannot be served stale bytes;
- cell windows that leave the table or are dropped with nothing holding them
  go into a small slot pool (`SLOT_POOL`, at most 8 buffers) and are reused
  for later windows of the same size (`slot_pool_take`), so a dropped and
  remade cell window costs no new host allocation. Pooled bytes are counted
  apart from live allocated bytes (`pooled`, `pooled_bytes`); a pooled buffer
  stops being a live shadow buffer until it is reused.

Each window carries its metadata: the window flag, its parent buffer, start,
length and allocated capacity, an allocation identity (`Shadow::id`), the
range asked of it (`asked`: lowest address, highest end), the last use tick
(`used`), its GPU state and write state (`pending`, `flights`, `before` and
the optional card side), its lifetime (the `Arc<Shadow>` strong count and
`host::references` on its buffer) and the invalidation flag.

The memory kinds stay apart:

- original title memory: the ranges `register`/`unregister` names on the
  title's own address space; a reference alone copies nothing;
- shadow metadata: `Entry` (start, end, `windows`), window keys
  `(start, len)` and `Shadow` fields; no bytes;
- materialised host ranges: windows (`Shadow` with `window`; cell windows and
  spans), pooled slot buffers (no shadow until reused) and per-view copies
  (`exact`); host bytes are allocated only when a range is asked for;
- GPU-visible resources: the host buffers shaders read (`Shadow::buffer`,
  `Shadow::gpu` address) and, where the card options are on, their card sides;
- cached data: the before-submission snapshots (`before`, `crate::land`; kept
  between submissions only with `VICTORY_KEEP_SNAPSHOTS=1`).

Refresh and write-back stay per shadow: the 64 KiB pages the title wrote since
the last copy come from title memory before a submission (`Shadow::update`),
and ranges shaders write go back after it (`Shadow::gpu_writes`,
`Shadow::copy_back`). A window holds one grid cell or a span of cells; the
pages copied are those the range covers, and the rest is zeroed host memory
until asked for (`window_use` with diagnostics). A view of a range-served
buffer gets a window of the range the view reads (`find_view`).

Lifetime: every window or copy is an `Arc<Shadow>`; lists, descriptor slots
and the pass over the heap hold it while they name it. A window removed from
the table is marked invalidated but keeps its bytes while anything still holds
it; a superseded window or one whose buffer unregistered is `host::retire`d,
so its buffer is released only after the GPU work that named it is done (no
use after free). Idle windows are let go by `let_go_idle`; title memory given
up or remapped lets in-place views go (`in_place_let_go`). Ranges are
validated before use: an empty range, one whose rounded end would pass the top
of the address space (`loose_in`), or an ask or view past its buffer's end
(`find`, `find_view`) is refused, and a `debug_assert` checks that every
window handed out holds its ask.

Diagnostics (`shadow::stats`, logged once a second by `host::Meter::frame` as
`shadow memory:` when anything happened): title buffers newly served by
ranges and logical KiB served by ranges of KiB registered (`logical_bytes`,
`range_logical_bytes`); whole copies made and KiB allocated; range asks of
range-served buffers, windows materialised and KiB allocated, window hits
reused, invalidated (count and KiB); KiB released; allocation failures; live
shadow buffers (whole copies, windows and view copies together) and KiB
allocated; then the Part 5 counters: window requests and KiB asked
(`window_asks`, `asked_bytes`), cross-window requests, spans and their
contiguous KiB (`cross_window`, `spans`, `span_bytes`), cell hits and misses
(`cell_hits`, `cell_misses`), KiB copied from title memory on refresh
(`copied_bytes`), active windows cached in the table now (`active_windows`), slot buffers
reused and their KiB (`slots_reused`, `slot_bytes`), and KiB pooled in how
many buffers (`pooled`, `pooled_bytes`). `copied_bytes` counts the copies of
`Shadow::copy` (the host refresh path); the opt-in card-window fetch paths are
not counted.
Logical sizes and allocated host capacity are named apart, and allocated is
not called resident (no resident reading is taken). The `copystat` memory line
still reports live copies and bytes from `LIVE`.

Measurements (D3DMetal under Wine, `measure_shadow_memory`, ignored by
default):

- `host.shared_buffer` allocation and map, mean of five: 64 KiB 464 µs, 1 MiB
339 µs, 4 MiB 1,224 µs, 16 MiB 908 µs, 64 MiB 2,464 µs. This is why small
buffers keep whole copies and `LARGE` is 16 MiB: a small whole copy costs
about one window allocation, while a 16 MiB buffer is four windows and its
whole copy is one allocation and one offset space.
- Representative 4.25 GiB set of 20 title buffers (4 × 512 MiB, 4 × 256 MiB,
8 × 128 MiB, 4 × 64 MiB), one 64 KiB range asked in each and a second in
four: 24 cell windows materialised (98,304 KiB allocated, 2.2% of the
4,456,448 KiB logical), 0 whole copies; all 24 first asks in 19.6 ms; a
reused window ask 0.058 µs; 2,024 range asks counted and 2,000 reused window
asks; after unregister 0 windows stay in the table, 24 are invalidated
(98,304 KiB), and after the holders are dropped and the submission watermark
passes: 0 KiB live allocated, 65,536 KiB released and 32,768 KiB pooled in 8
slot buffers (the pool keeps at most 8 buffers); 0 KiB copied from title
memory because the asks alone copy nothing until a refresh.
- Wine title run (D3DMetal, 240 s): 1,098,997 KiB (1.05 GiB) of title buffers registered at the end; the one large buffer (174 MiB) was served by ranges (178,176 KiB), with 0 whole copies of it and 45 small-buffer whole copies in all (24,768 KiB). 36 windows were materialised in all (159,744 KiB: 33 cell windows and 3 spans of 8 MiB), 114,300 window hits were reused, 3 cross-window requests made 3 spans (24,576 KiB) with 2 cell hits and 4 cell misses, 4 windows were invalidated (16,384 KiB), 2 slot buffers were reused (8,192 KiB), 0 KiB pooled at the end and 0 allocation failures. Live shadow buffers peaked at 81 (179,433 KiB allocated, not resident), with 32 windows cached at the end; 0 KiB was released. 114,336 window requests asked 62,178,598 KiB (about 59 GiB) and 8,045,538 KiB (about 7.7 GiB) were copied from title memory on refresh. The title stayed at 30.0-30.6 fps with 13 draws a frame on the startup screen, then moved past it into a scene change (6-12 draws a frame, 15.4-31.5 fps, compute shaders compiled) where the spans appeared; at the end it slowed to 0.3 fps (3,932.8 ms) at 5 draws and 1.4 fps (729.1 ms) at 3 draws while 11 mesh shader pipelines failed to compile under Wine/D3DMetal and were marked no-op, and the 240 s timeout ended the run before a playable world. The window was not viewed: the startup screen and the world-load stages (Prestream) are not confirmed, and the 4.5 GB host-copy baseline is not comparable because the world was not reached.
- The GTA VI world-load diagnostic baseline this targets: host copies of title
memory 306 MB → 4,469 MB (about 4.5 GB), card memory 1,752 MB → 6,201 MB
(about 6.2 GB), host textures 713 MB, pool 384 MB, RAM shortfall up to
1,395 MB, the Metal `required > max` warning and the Prestream stage. None of
these was re-measured in-game: the 4.25 GiB measurement above is synthetic (it
does not refresh from title memory; the addresses are not backed by title
memory), and the world-load growth and the Prestream stage were not reproduced
in the Wine title run.

Limits: a span duplicates the touched cells' bytes while it is alive (wholly
contained cell windows leave the table, holders keep theirs until retired),
and two windows that only partly overlap (two spans sharing a cell) duplicate
their shared cell while both are cached; covering reuse scans at most 256 keys
behind the ask; the slot pool keeps at most 8 buffers (32 MiB for 4 MiB cells)
and releases the rest; a root view's descriptor ends at its window's end (the
4 MiB cell boundary, or an existing spanning window), which bounds what a
shader reaches through that view; windows are
4 MiB cells unless `VICTORY_WINDOW_KB` is set, so one small range allocates
4 MiB of host capacity, of which only the pages read are copied; per-view
`exact` copies are unchanged; an allocation failure is counted and the ask is
refused (`None`, as before); no resident memory is measured; card-side copies
of windows stay opt-in (`VICTORY_CARD_WINDOWS_MB`, `VICTORY_WINDOWS_BAR_MB`).
Part 5 does not add an adaptive memory-pressure policy (Part 6), command-list
splitting, crash recovery or unified GPU diagnostics; the GTA VI world scene
was not reached in the Wine title run.

## Shaders

`victory_shader::ir::build` turns a native program into SSA, one
instruction per machine instruction. `victory_shader::structure` then
removes EXEC: lane masks become per-lane booleans, wave-wide mask tests
become per-lane branches, and vector instructions keep a guard only where
a lane can reach them with its EXEC bit clear. `victory_shader::resource`
traces each descriptor and scalar memory address to the root parameter it
comes from (table, heap, root descriptor or constant). A descriptor a
waterfall loop reads from the first lane (`v_readfirstlane_b32`) is traced
to the per-lane load or choice that gives each lane its own (a mask's
`v_cndmask_b32`, or an if/else whose arms each set it: traced on the paths
the lanes take, from structurisation), and accessed with a non-uniform heap
index in one pass. `victory translate`
runs every shader it finds (containers, SGD5 files) through these and
lists what they cannot handle yet.

### Indirect argument clamps

`victory_gpu::indirect` (one execution) and `indirect::batch` (many) clamp
the title's indirect arguments on the GPU before an indirect draw or
dispatch reads them. Each is an HLSL compute shader (`cs_5_1`) compiled on
first use with `D3DCompile` from `d3dcompiler_47`: Microsoft's on Windows,
`vkd3d-shader` under Wine. The root signature is made in code, because
under Wine `D3DCompile` does not embed `[RootSignature]`.

Compiler compatibility rules, from what `vkd3d-shader` 1.18 rejected:

- No indexed stores to `groupshared` memory (`E5017: Store to indexed TGSM`).
  Thread 0 of each group charges the group's records alone: it walks the
group's records (at most 64) again from the source or jobs buffer and zeros
those that do not fit, after a `DeviceMemoryBarrierWithGroupSync`. There
are no shared arrays.
- No stores to structured buffers: clamped arguments are written through a
  `RWByteAddressBuffer`; the list's `budget` is a `RWStructuredBuffer<uint>`
  touched by `Interlocked*` atomics only.

Registers: one execution binds `Record` (b0), `src_args` (t0), `count_buf`
(t1), `dst_args` (u0) and `budget` (u1); the batch binds `src0`-`src3`
(t0-t3), `jobs` (t4), `dst_args` (u0) and `budget` (u1).

When a clamp fails, the log names the shader (`clamp` or `batch`), the failing
stage (root signature, compile, pipeline state), the variant (`WIDEST`,
`REST`), the compiler's message and that no retry was made. A last warning
with stage `fallback` says what is done instead: a failed batch clamp falls
back to clamping one record at a time; a failed single clamp drops indirect
execution. With no host device the stage is `device` and the message says so.
Tests in `victory-gpu`
(`the_clamps_compile`,
`the_clamps_compile_to_cs_5_1_with_the_expected_bindings`,
`the_clamps_avoid_indexed_groupshared_stores`,
`an_indexed_groupshared_store_fails_on_wine`) check both shaders with the
compiler on the machine, their bytecode model and registers, and reproduce
the old E5017 failure.

### Indirect execution path

`list.rs`'s `execute_indirect` is the title's `ExecuteIndirect` entry. It
reads the signature layout (`crate::signature::layout`), which must name one
argument: draw (0), indexed draw (1), dispatch (2), mesh dispatch (10); the
console's single-pass dispatch (105) runs as a dispatch. It checks that the
argument buffer and the optional count buffer lie in title buffers, maps
the request to `draw::HostState::execute_indirect` and counts it
(`indirect::stats`). A request that does not run is counted with a
`Reason` (`signature`, `range`, `pipeline`, `clamp`, `prepare`, `other`)
and logged once per signature (`indirect execution dropped (first time for
this signature)`).

`HostState::execute_indirect(kind, stride, max, arguments, count)`:

1. The bound pipeline must be a host pipeline that matches the kind
   (graphics for draws, compute for dispatches, mesh for mesh dispatches).
   Skipped pipelines and switched-off builder pipelines are rejected before
   the clamp.
2. The argument copy is `stride * max(1)` bytes at `arguments`, and the
   count buffer, if given, 4 bytes at `count`; the count bounds the records
   in the clamp shader. `draw::host_signature(kind, stride)` makes and
   caches a command signature per `(kind, stride)` with no root arguments,
   so a signature never changes root state.
3. Records are clamped on the GPU before they run:
   - one execution, or any execution with a count buffer or `max != 1`:
     `indirect::bound` clamps `max` records into the list's scratch buffer
     at offset 0;
   - one record without a count buffer (`max == 1`): `open_batch` places up
     to 256 jobs (4 sources, 32 bytes a slot) in a batch clamp ahead of the
     executions that fill its table, or a `Window` clamps the records a
     title buffer walks in one pass ahead for draws by pipelines that store
     to no buffer (`bound_ahead`).
   The scratch buffer is `HostList::indirect_scratch`, reused across
   executions and submissions; it stays in `INDIRECT_ARGUMENT` until the
   next clamp moves it back to `UNORDERED_ACCESS`. The arguments' host copy
   is refreshed before the clamp so the GPU reads what earlier dispatches
   wrote. A clamp failure (`validate_layout` fails, or no pipeline) rejects
   the request (`Reason::Clamp`); unclamped arguments are never executed.
4. After the clamp, the execution's own prepare or bind runs and
   `ExecuteIndirect` is recorded with the scratch buffer, the count buffer
   and offset, followed by `list.count_command()`.

Barriers, per clamp (a single record, a window, or a batch of jobs):

- before the clamp dispatch, a UAV barrier and the scratch buffer's
  transition to `UNORDERED_ACCESS` order earlier shader writes (the title's
  argument and count passes) before the clamp reads;
- after it, a UAV barrier and the transition to `INDIRECT_ARGUMENT` order
  the clamp's writes before the indirect execution reads. The batch clamp
  omits the second UAV barrier: only the records must be visible, and the
  transition orders them.

Moving the scratch buffer out of `INDIRECT_ARGUMENT` also orders the next
clamp's writes after every earlier execution's reads of it; nothing else
writes it. Execution-to-execution ordering is the command list's own. The
scratch buffer, host copies and clamp resources stay alive through the
list. No global synchronisation is added: the host never waits on the
list's GPU work.

Diagnostics (`indirect::stats`): atomic counters for requests, validated
executions, records given to clamps, executions by path (single, windowed,
batched; `individual` includes the windowed subset), submitted draws and
dispatches, drops by reason, and clamp build failures. `records clamped`
counts the records a clamp was asked to clamp (a count buffer can leave
some inactive), and a batch job is counted when it is placed, even if its
execution later fails. There is no separate counter for a clamp dispatch
recorded, a clamp completed, or a GPU execution failure: the host does not
wait on GPU work and cannot see them. `host::Meter::frame` logs one line a
second while there are requests:

    indirect executions: <n> requests, <n> validated, <n> records clamped; <n> individual (<n> windowed), <n> batched, <n> submitted (<n> draws, <n> dispatches; recorded in lists, not GPU completions); <n> dropped (<reasons>); <n> clamp shader failures

A submitted execution is never counted as a GPU completion: the host does
not wait for a list's GPU work, so it cannot see one. Completion is shown
only by tests, which wait on a fence and read back what the executed
dispatches wrote.

Test workers under Wine: `vkd3d-shader` 1.18 has no `Interlocked*` methods
on `RWByteAddressBuffer` and embeds no `[RootSignature]` (warning W5302, no
RTS0 chunk), so `compile_cs` builds the worker's root signature in code
from its `RS` string when the compiled blob has none, and workers use
structured-buffer atomics at fixed words. On D3DMetal under Wine, atomics
to dynamically indexed structured-buffer elements lose every fifth group
(a plain `Dispatch` loses them the same way), so the wide-dispatch worker
marks each group with a raw byte store and keeps totals in the structured
buffer's fixed words. A worker whose root signature uses a static sampler
or another term `worker_root` does not parse is refused (and would stay
ignored under Wine). The other ignored worker tests stay `#[ignore]`d as
at HEAD: card measurements (`raw_loads_past_views`,
`descriptors_written_under_readers`, `new_blocks_under_readers`, ...),
WARP-only checks, and `host_list_budget_starts_empty_at_each_submission`
(its budget expectation fails on this branch at HEAD).

Measured on the D3DMetal device under Wine (`measure_indirect_paths` and
`batch_costs`, ignored by default): 256 single-record indirect dispatches
record in 1.33 ms with one clamp each and 1.35 ms batched, but submit and
wait take 3.48 ms against 1.03 ms (4.81 ms against 2.38 ms in total). At
2,355 dispatches, one clamp each takes 9.11 ms of GPU time, a batch every
48 executions 3.02 ms, every 5 executions 4.32 ms and every execution
10.67 ms (worse than none). The existing batching heuristics stay as they
are.

Limits: production has no GPU completion counter (a rejected execution is
counted with its reason; a GPU fault is not told apart from a hang), no
clamp-completed counter and no GPU execution failure counter. The device
tests call the clamp functions and `ExecuteIndirect` directly; the title
entry points (`list::execute_indirect` and `draw::HostState::
execute_indirect`) are covered by the stats test and code review, not by an
end-to-end test through a title signature stub. In-game validation is
incomplete: the title under Wine reached its account picker at 30 fps (13
draws a frame, `indirect=0`), not the world scene of the earlier failing
log (`frames=27 ... draws=3 dropped=230 indirect=239`, where `indirect=`
counts dropped indirect executions).

### Ambient stand-in

`victory_gpu::ambient` is the stand-in for the title's traced indirect light
(`VICTORY_AMBIENT`). Its passes are HLSL compute shaders (`cs_5_1`) in one
source (`SOURCE`), each compiled on first use with `D3DCompile` from
`d3dcompiler_47`: Microsoft's on Windows, `vkd3d-shader` under Wine. Their
compute pipeline states are made in code against one root signature built in
code (`[RootSignature]` is not embedded under Wine): root constants b0 (14
words, `Set`), `SRV(t0)` (depth), `UAV(u0)` (typed output image), root UAVs
u1 and u2 (cells and points, structured reads) and u3 and u4 (the same two
buffers, byte-address writes).

Passes: `keep` and `mean` (KEEP: light cells and the slow mean), `place`
(PLACE: where the cells are), `gather` (GATHER: per-point light; `SHARE`
shares cell loads through groupshared memory, `VICTORY_GATHER_SHARED`),
`raise` (RAISE: the packed light image), `clear_air` (AIR: clamps the air
volume), `clear_march` (MARCH: clamps the marched in-scatter) and the skin
fill (`FILL`; `VOLUME` fills a 3D image).

Root cause of the Wine failure (E5005): the earlier KEEP shader asked a
`RWTexture2D<float3>` for `GetDimensions`; `vkd3d-shader` 1.18 rejects it
with `E5005: Method 'GetDimensions' is not defined on type
'RWTexture2D<float3>'` (Microsoft's compiler accepts it). Image sizes now
come to the shader through the root constants (`width`, `height`, `slices`).
The host validates each image before a pass records work (`views_ok`,
`dims_ok`, `fill_ok`, `march_ok`): non-zero sizes, dispatch groups within
65,535, the expected format and unordered-access flag; `seen` clamps texel
samples into the image and `fill` and `raise` return before writes outside
the image.

The cells and points are four-word (16-byte) records in two device buffers,
read through `RWStructuredBuffer<uint>` views (u1, u2) and written through
`RWByteAddressBuffer` views of the same buffers (u3, u4), with a UAV barrier
between passes. Neither single route works under Wine on D3DMetal:

- `vkd3d-shader` 1.18 does not implement stores to structured buffers
  (`Structured buffers store is not implemented`) and has no `Load` on
  `RWByteAddressBuffer`; it compiles `Store` and `Store4`.
- `InterlockedExchange` on a structured buffer compiles, but D3DMetal under
  Wine addresses element `i` at word `i + i / 4`: vkd3d emits the coordinate
  as a scalar, and D3DMetal reads its y component as an extra byte offset.
  vkd3d's own SPIR-V emitter reads the same coordinate the same way. Probes:
  a structured atomic at elements 0, 4, 8, 12 lands at words 0, 5, 10, 15,
  while a plain structured load and a raw `Store` give the exact word.
- Typed `RWBuffer<T>` shaders compile with vkd3d 1.18, but D3DMetal's
  pipeline compiler overflows its stack creating their compute pipeline
  state, so they are not used.

Writes therefore go through `put_cells`/`put_points` (`Store` at `i * 16`
and +4, +8, +12) and reads through `cell`/`get_point`
(`cells[4 * i + 0..3]`). Typed `RWTexture2D` UAVs (u0) still carry the
outputs (radiance, scattered, marched, filled, light).

Validation and diagnostics: a pass that cannot run is refused and counted
with a `Reason` (`compile`, `pipeline`, `root`, `allocation`, `missing
view`, `dimensions`, `format`, `other`), with a warning logged at most once
for that case. A failed shader compile or pipeline creation logs the pass,
stage and compiler text: a required pass fails `make` (the stand-in does not
run, with warnings) and an optional pass (shared gather, march, fill) is
disabled with a warning; a failure never turns the stand-in off silently.
`ambient::stats` counts compile attempts, compiled shaders, compile
failures, created pipelines, pipeline failures, dispatches recorded in
lists, and refusals by reason. `host::Meter::frame` logs one line a second
while anything happened:

    ambient stand-in: <n> compile attempts (<ok> shaders compiled, <failed> failed), <n> pipelines created (<failed> failed); <n> dispatches recorded in lists (not GPU completions); <n> rejected (<reasons|none>)

A recorded dispatch is not a completed one: production does not wait on GPU
work and cannot see completion. The device tests wait on a fence and read
the outputs back.

Compiler compatibility: validated with `vkd3d-shader` 1.18 under Wine
(`target/wine-cx`, Apple D3DMetal, Apple M3 host) through `D3DCompile`
(`d3dcompiler_47`), shader model `cs_5_1`. Other compiler versions may
accept the old `GetDimensions` form or plain structured stores and behave
differently; Microsoft's `d3dcompiler_47` accepts the current shader.

Tests (`ambient::device`, on the host's D3D12 device under Wine on D3DMetal,
ignored when there is no host device): the old GetDimensions shader still
fails with E5005 on the machine's compiler; fill against the CPU reference
on 7 × 5 × 3, non-square, 9 × 9 × 3 volume and 1920 × 1080 images; keep and
mean against the CPU reference on 128 × 72 R11G11B10 (the slow mean reads
and writes one cell through two views); place, gather and raise against the
CPU reference on 1 × 1, 7 × 5, 13 × 9 and 160 × 90 images with non-zero
light cells; clear_air on a 5 × 3 × 4 volume and clear_march on 6 × 4
R16G16B16A16 (NaN, infinity, the cap, alpha kept); invalid and oversized
dimensions and wrong formats and flags; pipeline and allocation failures;
and stats stages and counters. The shared gather (`SHARE`, only with
`VICTORY_GATHER_SHARED`) stores to indexed groupshared memory, which
vkd3d 1.18 refuses with E5017, so it is off under Wine and not run by the
tests; the missing-view refusals in `draw.rs` are counted and warned once,
and have no device test. Sizes that are not multiples of the group size cover boundary
coordinates and thread-group boundaries. R11G11B10 results allow one step
of that format: D3DMetal truncates its mantissa on store.

Measured on the D3DMetal device under Wine (`measure_ambient_costs`, ignored
by default): compiling RAISE (`cs_5_1`) 36.8 ms (43,308 bytes); root
signature 0.13 ms; `CreateComputePipelineState` 0.11 ms; `make` of all
passes, root signature and both buffers 285 ms; `uav_buffer(73,744)`
0.23 ms; FILL 640 × 360 recorded in a list 24 µs, the same submitted and
waited for 340 µs. GPU memory: cells 73,744 B, points 691,200 B, and 4,096
descriptor slots of 24 B (98,304 B) for the fill views.

Limits: production has no GPU-completion or GPU-failure counter (dispatches
are counted when recorded in a list); compile and pipeline creation happen
once per pass, so a failure is logged once. GTA VI under Wine reached the
account picker at 30 fps (13 draws a frame) with no ambient compile error
and no ambient dispatch; the world scene was not reached, so in-game
ambient rendering is not verified and this part does not claim the title's
world loading is fixed.
