# HorizonLite world-data pipeline (1.0.0-rc11)

## A. Resident client chunk capture

1. On world join, scan configured chunk coordinates in deterministic row-major order using non-loading `getChunkNow` checks.
2. Queue resident chunks; no near-first/far-first priority is applied.
3. Capture the 16×16 surface sample up to `captureBatchPerTick` per client tick.
4. Enqueue a separate lower-priority volumetric pass, limited by `voxelCapturePerTick` and bounded by `cacheLimit`.
5. Later `ClientChunkEvents.CHUNK_LOAD` arrivals enter the same queues.
6. Surface and volume samples read block/model/tint data on the client thread; immutable data is then published to storage and background mesh jobs.
7. Resident chunks are periodically re-sampled. Stale/forced chunks can replace volume data so player-mined passages refresh on the configured interval; this is not an immediate per-block callback.

## B. Provisional base-noise preview (O)

1. Available only in single-player through the local integrated server.
2. Uses the current dimension generator's base height/column on the server thread.
3. Samples one position per 4×4 horizontal surface cell and expands it to the 16×16 surface grid.
4. Samples are provisional; O does not create a 3D volume sample and is not suitable for villages, structures, trees or underground features.
5. Exact FEATURES-stage samples replace provisional samples; provisional samples cannot downgrade exact samples.

## C. Vanilla survival world generation (G)

Uses `getChunkFuture(..., ChunkStatus.FEATURES, true)` through the integrated server. The requested FEATURES stage is used so the LOD can copy generated terrain, carver results, structure pieces/references and placed features such as village buildings and trees. It does not wait for later lighting/spawn/FULL promotion.

The selected dimension is captured when G starts and resolved through `server.getLevel(targetDimension)`. The same sampler uses the selected chunk's actual minimum build height and height range; cache storage is namespaced by the dimension identifier. Therefore the code path is dimension-generic for Overworld, Nether and End. G must be started separately in each dimension. The source is not yet validated against an actual game world in all three dimensions.

The returned `ChunkAccess` may be a `ProtoChunk`, not a `LevelChunk`. On the server thread the implementation copies the 16×16 surface sample, a 3D volume sample over the current dimension's build height, eight-position occupancy masks, and the individual block states needed for sparse material overrides. G is opt-in and single-player only. Vanilla may persist generated intermediate chunk data, so the world save can grow. Use a backup/copy of important worlds before large-radius generation. The pending dispatch queue is re-sorted nearest-first whenever the player changes chunks. Already in-flight requests are left alone, while unsubmitted requests near the player move to the front. The far-field surface sample retains the highest leaf/log canopy instead of stripping forests to ground level.

## D. Volumetric sampling and meshing (RC11)

- A chunk is represented as an 8×8 horizontal grid with two-block vertical layers; each cell covers a 2×2×2 block region.
- All eight actual block positions are checked. An eight-bit occupancy mask preserves each constituent block's solid/air state, so one-block passages are not removed by a majority threshold.
- A dominant palette material is stored per cell, plus sparse per-block overrides where a mixed cell differs from its dominant state. Uniform stone/terrain stays compact; ores, logs, leaves and structure materials preserve their individual texture/color inside the fine tier. Overrides are bounded per chunk to keep cache pages predictable.
- The renderer emits exposed block-sized cube faces from occupancy and uses the sub-block's material index. Non-full-cube outline shapes are separately quantized to 4×4×4 sub-voxels and meshed in both inner and far tiers when not eligible for merging. This preserves caves, thin tunnels and structure gaps inside the active 3D radius; non-cube block models remain approximations.
- Full 3D geometry is rendered within 8/16/24 chunks by detail profile. Beyond that inner radius, saved volume data is merged into a cheaper 4-block coarse 3D mesh up to the configured LOD radius; narrow passages simplify with distance. Missing volume samples fall back to the surface heightfield.

## E. Storage

- 8×8 chunk page files.
- Deflate BEST_SPEED, CRC32, bounded compressed/raw sizes, atomic replacement with fallback.
- Format 8 stores dimensions, palette, dominant material IDs, occupancy masks, sparse per-block material overrides and sparse per-block partial-shape masks. Formats 1–7 remain readable; format-5 legacy 4×4×4 volume uses the legacy mesh.
- Merge-on-write preserves older volume data when a surface-only update arrives.

## F. Multiplayer

The client only captures data already received and loaded. Unseen multiplayer terrain requires a compatible server data source or imported data. No multiplayer server feed or safe `.mca` importer is included.

## G. Ore survey

An independent scanner samples client-loaded `LevelChunk` data only. It reports sampled hits, not a complete block census; results are session-only and do not know about unseen chunks. The voxel sampler separately preserves block-level occupancy and per-block materials in the fine tier; the distant 4-block tier merges only uniform, fully solid full-cube groups; mixed materials, partial shapes and air-containing groups retain per-block geometry.
