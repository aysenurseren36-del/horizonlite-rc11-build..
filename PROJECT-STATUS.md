# HorizonLite 1.0.0-rc11 project status

## Scope

- Live entities are intentionally out of scope.
- Highest-priority content: survival terrain, villages/generated structures, caves, underground passages/mines, narrow tunnels, trees, Nether terrain/structures, and End islands/structures.
- Target: Minecraft 26.1.2, Fabric Loader 0.19.5, Fabric API 0.155.3+26.1.2, Java 25, Loom 1.18.4, Gradle 9.6.1.

## Implemented in source

### Surface and world dimensions

- 16×16 height/tint/five-face atlas UV samples, stepped relief, mip levels 1/2/4/8/16, neighboring boundary stitching and dynamic vanilla/LOD handoff.
- 48-chunk default LOD radius. The generation bridge uses the selected `ResourceKey<Level>` and the actual `ChunkAccess` height range; cache directories are separated by dimension identifier. This source path is dimension-generic for Overworld, Nether and End, and G must be started separately in each dimension.

### Survival and generated content

- Single-player G requests vanilla `ChunkStatus.FEATURES`, not the surface-only base-noise preview. It is intended to obtain generated terrain, carvers, structure pieces/references and placed features such as villages/mineshafts/fortresses/end cities and trees when present in the returned chunk data.
- Each returned FEATURES chunk contributes a surface sample (including the canopy silhouette) and a 3D volume sample. Loaded chunks are also sampled, including current block states.
- Pending integrated-server worldgen requests are sorted nearest-first when the player changes chunks; already in-flight generation requests are not reordered. Resident loaded-chunk discovery itself remains a deterministic row-major scan.
- Both generated and already-loaded surface capture keep the highest leaf/log canopy, preventing forest silhouettes from being reduced to ground level.
- Loaded chunks are periodically re-sampled (60-second default), so mined passages and player edits can eventually replace stale cached volume data; this is not instant.
- O mode remains provisional and surface-only; it does not contain villages, structures, trees or caves.

### 3D volume, tunnels and materials

- Current samples use an 8×8 horizontal grid with two-block vertical layers. Each 2×2×2 macro-cell inspects all eight actual block positions and stores an exact eight-bit solid/air occupancy mask.
- Fine-tier mesh emits individual exposed block faces. One-block air openings, thin tunnel passages, cave gaps and structure doorways are retained inside the active 3D radius.
- Format 8 stores a dominant palette material per cell plus sorted sparse per-block material and 4×4×4 shape overrides. Fine-tier ore, log, leaf and mixed construction blocks can use their own material instead of inheriting the cell's representative block. Material overrides are capped at 16,384 per chunk; non-cube shape overrides are capped at 4,096 per chunk for bounded mobile mesh/storage cost.
- High-detail volume radius is 8 / 16 / 24 chunks for Balanced / High / Full Detail. In the outer 4-block tier, fully dense, uniform full-cube groups merge into one coarse cube; any group containing air, per-block material overrides or non-cube shapes retains block-level detail. Mixed ore/building materials and narrow passages therefore survive the far-tier simplification.
- RC7/RC8 format-5/6 and RC9 format-7 pages remain readable. Legacy 4×4×4 samples retain their legacy low-cost mesh.

### Trees and structures

- FEATURES-stage and client-loaded block data include structure blocks, village buildings, logs, leaves, and generated vegetation when those chunks are available. Sparse material overrides improve mixed roofs, trunks, leaves and building materials in the fine tier.
- Stairs, slabs, fences, panes and other non-full-cube outline shapes are approximated with 4×4×4 sub-voxel surface geometry in both inner and far tiers when their group is kept unmerged. Tagged flowers/crops/saplings with empty outline shapes receive a crossed-plane silhouette instead of a solid full-cube fallback. Invisible fluid states are quantized to four vertical fill layers; waterlogged solid blocks retain their block material. These are approximations, not exact baked-model quad capture or fluid rendering. Fully uniform solid full-cube groups remain coarse.

### Storage, UI and data tools

- 8×8 chunk pages, Deflate BEST_SPEED, CRC32, bounded payloads, atomic replacement, merge-on-write and backward compatibility.
- First-world Control Center, L shortcut, performance profiles, live HUD counters and sampled ore radar.
- No live entity LOD.

## Known gaps / not complete

- No compiled JAR, Java 25 Gradle build, Minecraft 26.1.2 launch, or visual verification in Overworld, Nether and End.
- No Zalith Launcher 2 / MobileGlues / Mali-G52 run, FPS/RAM/thermal benchmark, or shader/optimization-mod compatibility matrix.
- The far-field tier still simplifies fully dense regions and can lose small material/model details there. Mixed/air-containing 4-block groups retain individual block occupancy, but visual precision and mesh cost are not yet benchmarked.
- Partial block geometry is only a 4×4×4 outline-shape approximation. Exact baked-model quad extraction is still missing, especially for torches, rails, custom models, rotations and model UVs. Fluid animation, flow direction and translucent blending are approximate. Block edits refresh on an interval.
- No `.mca` importer, multiplayer server LOD feed, stable multiplayer cache key, persistent GPU-mesh hierarchy, exact fog blend or block-entity LOD. Ore survey summaries remain session-only and sampled, not a complete ore census.

RC11 is a stronger survival-focused source candidate, not a finished Voxy/Distant Horizons replacement.
