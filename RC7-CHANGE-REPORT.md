# HorizonLite 1.0.0-rc7 change report

## 3D terrain data and render pass

- Added `LodVoxelSampler`: 4×4 horizontal macro grid and four-block vertical layers, sampled at eight points per 4×4×4 cell.
- Added immutable `LodVoxelChunk` with short material indices, per-material color/five-face atlas UVs, and compact packed visibility masks.
- Added a complete exposed-face macro-voxel mesh in the inner radius; it replaces the heightfield there so a flat terrain sheet cannot hide caves.
- The inner 3D mesh includes exterior terrain, cliffs, coarse trees/vegetation, overhang undersides, cave floors/ceilings/walls and sampled ore materials. Its radii are 8/16/24 chunks for Balanced/High/Full Detail; the outer surface heightfield continues farther.
- Mineral materials detected by any volume sub-sample are retained, so exposed ores can appear in the 3D mesh. The 4-block cell can visually exaggerate individual blocks.

## Capture and storage

- Surface capture and volume capture use separate per-tick budgets. The pending volume queue cap now follows the configured cache limit rather than discarding nearly all work during the large surface sweep.
- Single-player FEATURES-stage generation copies a coarse volume sample; O/base-noise preview stays provisional and surface-only.
- Added page format 5 for optional volume payloads. Formats 1–4 remain readable; merge-on-write keeps old volume data when a new surface-only sample arrives.
- Added regression coverage for volume palette/mask APIs, v5 round-trip/merge, and v4 compatibility.

## Verified in this workspace

- `python3 tools/validate_project.py` — passed, including pure-Java mip/volume/storage regression tests.
- `fabric.mod.json` and workflow YAML parse checks — passed.
- ZIP integrity and checksums — recorded separately at package time.

## Not verified

- No Java 25 Gradle/Loom build was run (workspace has Java 21 and no Gradle).
- No live Minecraft 26.1.2 render inspection, Zalith/MobileGlues/Mali-G52 run, FPS/RAM/thermal benchmark, or compatibility test with shaders/optimization mods was performed.
- RC7 is a source release candidate, not a finished Voxy/Distant Horizons replacement or a zero-bug stable build.

## Final source audit notes

- Removed the obsolete cave-only renderer path; the active inner-radius path is the exposed-face volume mesh that replaces the heightfield for volume-capable chunks.
- Quartz detection uses the concrete vanilla `Blocks.NETHER_QUARTZ_ORE` block in both the voxel sampler and ore survey rather than assuming a vanilla `BlockTags.QUARTZ_ORES` field.
- The three 1,536-bit visibility masks use 72 longs total (576 bytes), not 72 bytes. The data class and changelog record the correct memory size.
