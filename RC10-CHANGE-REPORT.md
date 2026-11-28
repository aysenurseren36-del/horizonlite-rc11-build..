# HorizonLite 1.0.0-rc10 change report

## Main implementation
- Samples non-full-cube outline geometry as sparse 4×4×4 sub-voxel masks per block.
- Caps sparse shape overrides at 4,096 per chunk to bound capture and disk/RAM cost.
- Renders partial block shapes as 0.25-block surface voxels with neighboring sub-cell face culling in both inner and far volume tiers; exact cross-chunk sub-cell culling is used when compatible neighbor volume data exists.
- Persists the new shape masks in region page format 8. Formats 1–7 remain readable; format-7 material overrides load with empty shape data.
- Changes the far 4-block tier to merge only fully occupied, uniform, full-cube groups. Groups containing air keep their exact 64-block occupancy and block-level meshing, preserving one-block passages at long range. Groups containing sparse material overrides (ore/log/leaves/building palette) or partial block shapes also avoid merging, preserving those details.
- Keeps the existing 2×2×2 occupancy model, material overrides, ore prioritization and dimension-specific worldgen capture.

## Important limitations
- 4×4×4 shape quantization is approximate, not exact vanilla baked-model geometry. Fence, stair, slab, pane and trapdoor silhouettes improve but can still look blocky.
- Partial-shape rendering also applies in the far 4-block tier whenever a group is not eligible for merging. Only completely full, uniform, full-cube groups are collapsed; mixed/air-containing groups retain block occupancy. The far tier still has coarser detail and can look blocky.
- This change does not add an MCA-region importer, multiplayer LOD feed, entity LOD, animated fluid rendering, or custom block model extraction.
- Java 25 Fabric build, Minecraft launch, Zalith/MobileGlues and Mali-G52 performance are not verified in this environment.

## Verification
- `python3 tools/validate_project.py` runs source invariants and pure-Java storage/LOD tests, including format-8 shape-mask roundtrip and format-7 compatibility.
- These checks do not compile Minecraft/Fabric-linked classes or prove in-game visual correctness/performance.
