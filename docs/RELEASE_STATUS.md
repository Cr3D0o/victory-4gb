# Release status — VIctory 4 GB v0.6.0 (Part 7)

- Semantic version: **0.6.0** (previous tag `v0.5.0`)
- Release title: **Elvora v0.6.0 — Part 7: Metal Command Submission Optimisation**
- Code commit: `c39f1bdee1024b54c8210c2f8103e3a169e185a1`; tag `v0.6.0`
- Branch: `codex/fps20-4gb`, with this documentation, data and image refresh on top of the tag
- Local artifact: `target/elvora-v0.6.0-windows-x86_64.zip` (not committed; `target/` is ignored)
  - Contents: `victory.exe`, rebuilt `README.md`, `CHANGELOG.md`
  - Archive SHA-256: `531436322f476044e8385f4c1690cd2444e75e57b07193f4f94aa9a85e8d47ea`
  - `victory.exe` SHA-256: `9fe6705ce6334dbc35c1a29705320460fae257e0d654f1be0bd6e92d9ddccfb1` (unchanged)
- GitHub publication: **blocked**
  - `git push origin HEAD:refs/heads/codex/fps20-4gb` and `git push origin v0.6.0` return HTTP 403 with `remote: Permission to Dathinel/victory-4gb.git denied to Cr3D0o.`
  - `gh release create v0.6.0` exits 1 with `tag v0.6.0 exists locally but has not been pushed to Dathinel/victory-4gb, please push it before continuing or specify the --target flag to create a new tag`
  - No remote v0.6.0 release URL or download link exists yet.
