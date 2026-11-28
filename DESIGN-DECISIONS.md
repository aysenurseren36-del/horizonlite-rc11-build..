# Design decisions 1.0.0-rc11

- Keep a 16×16 surface heightfield for broad 48-chunk terrain coverage, with a separate 3D volume layer for survival caves, tunnels, structures and trees.
- Use 2×2×2 macro-cells with one occupancy bit per actual block. This preserves thin one-block openings without sampling only a majority of the cell.
- Keep a dominant material per macro-cell and sparse per-block material overrides for mixed cells. This preserves ore, log, leaf and mixed structure materials without keeping eight full material IDs for every uniform cell. Cap overrides at 16,384 per chunk.
- Render each occupied constituent block as exposed faces in the inner 3D radius. Non-full-cube outline shapes are quantized to 4×4×4 sub-voxels and share atlas UV subsections; do not draw a continuous heightfield roof over the volume mesh.
- Keep vanilla `ChunkStatus.FEATURES` as the authoritative single-player world-generation path for generated structures, carvers and placed features. The same path targets the current Overworld, Nether or End dimension; G must be started separately in each. Keep O/base-noise preview explicitly surface-only and provisional.
- Re-sample loaded chunks periodically and replace stale volume samples so player-mined/modified terrain can reach the cached LOD. Immediate block-update hooks are not yet implemented.
- Use 2-block detailed volume geometry within 8/16/24 chunks. In the far 4-block tier, merge only completely solid, uniform full-cube groups; groups with any air, mixed materials or non-cube shapes retain block-level occupancy/material/partial geometry. This trades extra mesh work near caves/structures for mobile savings in dense rock.
- Preserve format-5/6/7 pages via legacy readers; store sparse material and partial-shape overrides in format 8.
- Keep loaded-chunk discovery deterministic, but prioritize integrated-server generation nearest-first after each player recenter. This gives the player useful local terrain before the far edge of a large radius; in-flight requests are not reordered or cancelled.
- Preserve canopy tops in both loaded and generated surface samples. For tagged plants whose outline shape is empty, use a small crossed-plane silhouette rather than a false full cube. Quantize invisible fluid fill into four vertical slices while keeping waterlogged solid block materials.
- Never claim Voxy/Distant Horizons parity, zero bugs, mobile performance, or full build success without corresponding tests.

## Persistence and startup behavior

LOD page files are a durable cache, not a mirror of the in-memory cache. RAM eviction cannot delete older samples. Updates merge into the existing 8×8 chunk page; provisional samples cannot overwrite exact FEATURES samples. Format 8 stores grid dimensions, occupancy masks, a dominant material palette, sparse per-block material overrides, sparse 4×4×4 partial-shape masks and directional UV rectangles. Readers retain compatibility with formats 1–7.

Page reads/decompression run on a single worker and are applied on the client thread only if the same world is still active. The terrain pipeline is opaque and depth-writing. Culling remains disabled because generated cliff/cave quads can have different vertex winding.
