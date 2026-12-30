# Changelog

Notable changes to this tree. Versions follow semantic versioning; the
workspace version is the version of `victory.exe`. Each milestone produces a
semantic-versioned GitHub release with build artifacts.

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
  formats, missing views, compile failures, pipeline failures, allocation
  failures and stats stages.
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
