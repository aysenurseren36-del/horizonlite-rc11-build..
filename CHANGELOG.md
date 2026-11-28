## 1.0.0-rc11 (2026-11-28)

- Re-prioritized pending integrated-server terrain generation by squared distance from the player's current chunk, recalculating the queue when the player moves. Already in-flight requests are not reordered.
- Preserved the highest leaf/log canopy in both generated-chunk and already-loaded-chunk surface captures instead of stripping the surface sample down to bare ground.
- Added a lightweight crossed-plane silhouette for vanilla flower/crop/sapling states whose outline shape is empty, avoiding the previous full-cube fallback for these tagged plants.
- Added four-slice vertical fluid-fill approximation for invisible fluid block states; waterlogged solid blocks retain their own block material instead of being replaced by a fluid material. Animated waves, flow direction and exact translucent blending are not reproduced.
- Extended the pure-Java validator to cover plant masks, fluid fill quantization, nearest-first queue invariants and matching loaded/generated canopy behavior.
- No page-format change; format 8 remains readable. This is still a source candidate, not a built or in-game-tested release.

## 1.0.0-rc10 (2026-11-28)

- Added sparse per-block 4×4×4 outline-shape masks for non-full-cube blocks such as stairs, slabs, fences, panes and trapdoors.
- Added inner- and far-tier sub-voxel surface meshing with neighbor-face culling; cross-chunk sub-cell culling uses compatible neighbor volume data when available.
- Capped stored partial-shape overrides at 4,096 per chunk to keep Android cache and mesh cost bounded.
- Bumped persistent page storage to format 8; formats 1–7 remain readable.
- Added pure-Java checks for partial block shape lookup, page format-8 round-trip and format-7 backward compatibility.
- This remains a source candidate: full Minecraft/Fabric build and target-device tests are not available in this environment.

## 1.0.0-rc8 (2026-11-28)

- Replaced sparse 4×4×4 volume sampling with 2×2×2 macro-cells that inspect all eight block positions.
- Added per-block occupancy masks and block-sized exposed-face meshing to preserve one-block tunnel openings, cave passages and narrow structure gaps.
- Kept vanilla `ChunkStatus.FEATURES` as the survival-generation path for generated structures, villages, carvers and placed features. O remains surface-only.
- Added stale/forced volume recapture for loaded chunks so survival edits can refresh the volume cache on the configured interval (60 seconds by default).
- Bumped persistent page format to 6; formats 1–5 remain readable, including the legacy RC7 volume renderer.
- Updated Control Center labels, key descriptions and project documentation for the survival/structure/cave focus.

## 1.0.0-rc7 (2026-11-28)

- Added first coarse exposed-face volumetric LOD layer for terrain, overhangs, caves, vegetation and sampled ores.
- Added storage page format 5 with backward compatibility for formats 1–4.
- Added Control Center, live cache/worldgen HUD and incremental ore survey.
- Source-level validation passed; no Java 25 game build or Android runtime benchmark was claimed.

## 1.0.0-rc6

- Added improved surface materials, atlas UVs, persistent page storage and capture queue refinements.

## 1.0.0-rc5

- Added earlier mobile-oriented surface terrain LOD and control foundations.
