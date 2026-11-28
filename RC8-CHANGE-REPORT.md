# HorizonLite 1.0.0-rc8 change report

## Survival-critical volumetric changes

- Replaced RC7's eight sparse points in a 4×4×4 macro-cell with a 2×2×2 macro-cell that inspects all eight actual block positions.
- Added an eight-bit occupancy mask per macro-cell. Each bit maps to one of its eight blocks, preserving one-block tunnel openings, cave passages, doorways and narrow structure gaps.
- Updated the volume mesher to emit individual exposed block faces from those masks. The 3D pass still replaces the surface heightfield in the inner detail radius.
- Added a far-field 4-block volumetric tier from the captured 2-block data. It keeps broad village/building silhouettes, tree masses and larger cave shapes volumetric through the configured LOD radius while simplifying small passages and details.
- Prioritized ore states and logs when selecting the representative material for a mixed cell. Material remains approximate per 2×2×2 cell to control mobile memory and palette overhead.
- Kept the original 4×4×4 legacy renderer for old RC7 page data.

## Structures, trees and survival updates

- G remains the authoritative single-player path: it requests vanilla `ChunkStatus.FEATURES` and transfers both surface and volume samples. This is the path for generated structures/villages, carvers and placed features such as trees; O remains surface-only and provisional.
- Client-loaded chunks are re-sampled on the configured interval (60 seconds by default). A volume recapture now replaces an existing cached volume when the chunk becomes stale or is force-reloaded, so player-mined passages do not remain permanently frozen at their first sample.
- Updated the Control Center label and Turkish/English key descriptions to distinguish survival structure/cave generation from the surface-only preview.

## Persistence and compatibility

- Bumped page storage from format 5 to format 6. Format 6 adds grid size, cell size and per-cell occupancy masks.
- Kept readers for formats 1–5. Format-5 4×4×4 volumes load as legacy fully occupied macro-cells and render through the old low-cost path.
- Added pure-Java tests for single-block occupancy/tunnel preservation, format-6 round-trip, and reading format-5 volume pages.

## Verified in this workspace

- `python3 tools/validate_project.py` — passed. This runs source invariants and compiles/runs the pure-Java LOD/mip/storage tests.
- English and Turkish locale JSON — parsed successfully.
- The source ZIP will be integrity-checked and SHA-256 recorded when packaged.

## Not verified

- The environment has OpenJDK 21 and no Gradle installation; it does not meet the project's Java 25 / Gradle 9.6.1 target. No full Fabric/Loom compile was run.
- No Minecraft launch, target Android/Zalith/MobileGlues/Mali-G52 test, GPU validation, FPS/RAM/thermal benchmark or screenshot-based visual check was run.
- This release does not claim exact per-block block-model rendering, full per-block detail beyond the configured inner detail radius, immediate block-update capture, or parity with Voxy/Distant Horizons.
