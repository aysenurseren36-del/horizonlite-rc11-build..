# HorizonLite 1.0.0-rc9 change report

## Survival material fidelity

- `LodVoxelSampler` now retains the actual `BlockState` for each occupied one of the eight positions in a 2×2×2 cell.
- `LodCache` emits a dominant material per cell plus sorted sparse overrides for sub-blocks whose material differs. The renderer resolves each fine-tier block's own palette index.
- A diamond/iron/quartz/ancient-debris block therefore no longer causes neighboring stone blocks in the same macro-cell to render as ore. Logs, leaves and mixed construction materials receive the same per-block treatment.
- Sparse overrides are capped at 16,384 per chunk. Extremely mixed/pathological cells beyond that cap fall back to the dominant material to bound memory and storage.

## Overworld / Nether / End pipeline

- The integrated-server generation bridge captures the selected `ResourceKey<Level>` and resolves that actual dimension. The sampler uses each `ChunkAccess` build-height bounds rather than a fixed Overworld height.
- Disk cache paths already include the current dimension identifier, so Overworld, Nether and End pages do not collide.
- Vanilla `ChunkStatus.FEATURES` is requested for the active dimension, which is the code path intended to capture generated structures and placed features. Users must start G separately in each dimension.
- This is dimension-generic source implementation, not yet visually verified in-game in all three dimensions.

## Storage and compatibility

- Bumped page format 6 to format 7; format 7 adds a bounded count of sorted `(cell/sub-block key, palette material)` overrides.
- Formats 1–6 remain readable; format-5 legacy 4×4×4 and format-6 occupancy-aware 2×2×2 payloads retain their previous render paths.
- Added pure-Java tests for exact per-block material lookup, sparse override round-trip, format-6 compatibility, and legacy format-5 pages.

## Verification actually performed

- `python3 tools/validate_project.py` — passed; pure-Java data/mip/storage code compiled with the installed JDK 21, tests ran, JSON/static source invariants passed.
- The new Fabric/Minecraft-linked sampler, cache, worldgen and renderer classes were not compiled against Minecraft because the environment has OpenJDK 21 and no Gradle installation, while the project requires Java 25 / Gradle 9.6.1.
- No JAR, game launch, Overworld/Nether/End screenshots, Zalith/MobileGlues/Mali-G52 run, FPS/RAM/thermal benchmark or shader/mod compatibility test is claimed.

## Remaining accuracy limits

- Full per-block material fidelity applies inside the 8/16/24-chunk detail tier. The far tier is simplified to 4-block 3D cells, so thin tunnels and small rooms are not guaranteed at maximum distance.
- Non-cube models (stairs, fences, panes, doors, signs, plants, custom models) are approximated as cubes; animated/translucent fluids are not exact.
- Block edits refresh on a configured interval, not instantly. There is no `.mca` importer or multiplayer LOD feed.
