# Release status — VIctory 4 GB v0.6.1 (Part 8)

- Semantic version: **0.6.1** (previous tag `v0.6.0`)
- Release title: **Elvora v0.6.1 — Part 8: GPU Synchronisation & Crash Recovery**
- Code commit: `2449295ae191a499f942fc7d3858c9ded79137ec`; annotated tag `v0.6.1`
  (this release-status docs commit follows the tag)
- Branch: `codex/fps20-4gb`
- Local artifact: `target/elvora-v0.6.1-windows-x86_64.zip` (not committed;
  `target/` is ignored)
  - Contents: `victory.exe`, rebuilt `README.md`, `CHANGELOG.md`
  - Archive SHA-256: `3f17f3f60948737cd2784e09603d5cb5408323bca1b7f49c530fb8a5c957f1ec`
  - `victory.exe` SHA-256: `af93adfc69b399ffec913da178bf4a23858d1e386313ddcfb9042dce9f1860b9`
- GitHub publication: **blocked**
  - `git push origin HEAD:refs/heads/codex/fps20-4gb` and `git push origin v0.6.1`
    return HTTP 403 with `remote: Permission to Dathinel/victory-4gb.git denied to Cr3D0o.`
  - `gh release create v0.6.1 ...` exits 1 with
    `tag v0.6.1 exists locally but has not been pushed to Dathinel/victory-4gb, please push it before continuing or specify the --target flag to create a new tag`
  - No remote v0.6.1 release URL or download link exists yet.

## Verification summary

- Relevant Wine suites: **163 passed, 5 ignored, 0 failed** across
  `sync::tests` (20), `fence::tests` (3), `queue::tests` (5),
  `queue::behind::tests` (4), `submit::tests` (21/1 ignored),
  `host::submit_tests` (7), `host::late_tests` (4), `host::relay_tests` (4),
  `host::tests` with descriptor skipped (13), `mem::tests` (16/1 ignored),
  `indirect::tests::host_*` (9/1 pre-existing ignored), `list::tests` (2) and
  `shadow::` (55/2 ignored, run with `--test-threads=1`). `victory-gpu`
  clippy passes with 0 warnings.
- The full parallel library run additionally hit pre-existing Wine/D3DMetal
  failures in `descriptor::host::tests` (2), `pipeline::library`
  rejected-blob, `resource` depth-twin root signature and
  `root::tests::malformed_blobs_are_rejected_by_the_host`, and stalled in
  unrelated virtual-memory/watch tests. Those modules are untouched by Part
  8; the failing cases reproduce individually.
- `sync::tests` is simulated failure testing, not real Metal hardware fault
  injection. The upload-ahead copy-worker path has no hardware fault test.
- Tracking overhead in the Wine debug unit test: 20,000 submissions in
  359.94 ms (18.00 µs each); bookkeeping only, not a frame-time result.
- Final GTA VI direct launch (Wine D3DMetal, Apple M3 8 GB, 180 s,
  `VICTORY_SKIP_CPU_CHECK=1 VICTORY_LATE_WAIT=1 VICTORY_RELAY=1`): stayed on
  the startup screen at 30.0 fps and 13 draws/frame with 0 dropped frames,
  26 cached shaders, 0 compile failures, 0 failed fences (last diagnostic
  window: 124 requests, 152 parts, 0 failures, 124/124/0 fences), pressure
  ELEVATED (3 transitions), accounted host 829 MB (textures 797 MB, shadow
  32 MB) and GPU 512 MB. No Metal error, `Unsignaled CrossQueueBarrier` or
  Elvora device-lost diagnostic appeared before the timeout. It did not reach
  Prestream, a scene change or a playable world. An earlier run before the
  final audit fixes reached a low-draw loading state under CRITICAL pressure,
  hit Metal `MTL4CommandQueueErrorDomain` OutOfMemory at about 143 s and
  exited code 1; that Metal queue error is not returned through D3D12 and is
  not fixed by Part 8. `Unsignaled CrossQueueBarrier` was not found in the
  repository source or saved logs and is not claimed resolved.

## Known limits in this release

- D3D12/D3DMetal does not expose Metal command-buffer status/NSError fields
  directly; `MetalErrorInfo` fields exist and are recorded only when a
  diagnostic layer supplies them. Real Metal OOM errors can bypass D3D12 and
  therefore bypass Elvora's sync recovery.
- No Metal device reset or re-creation is implemented. Level 3 marks the
  device unavailable; Level 4 uses the existing fatal crash reporter with a
  bounded 4 KiB sync snapshot.
- Memory-manager eviction/allocation still uses the Parts 4–7 policy. Part 8
  tracks host-list resources, marks them `Abandoned`/`SafeToReclaim` and
  refuses unsafe `reclaim_resource` calls; it is not a replacement allocator.
- A live device with a genuinely hung (but not removed) fence keeps waiting
  with warnings after the hard threshold; queue fence waiters do hard-timeout
  and stall their queue when the wait loops evaluate timeouts.
- Part 7's atomic closed-command-list limit remains. Parts 9–10 (unified GPU
  diagnostics dashboard and final GTA VI optimisation milestone) are not
  implemented.
