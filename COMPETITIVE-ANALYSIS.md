# Capability position — HorizonLite 1.0.0-rc11

HorizonLite remains an experimental source project, not a feature-equivalent Voxy or Distant Horizons replacement.

## Current strengths

- A 48-chunk surface heightfield with paged storage, background mesh building and bounded caches.
- A 3D inner volume that preserves individual solid/air positions within 2×2×2 cells, including one-block tunnel openings.
- Sparse block-material overrides retain ore, log, leaf and mixed structure materials in the fine-tier mesh.
- Single-player FEATURES-stage generation uses the current dimension, intended for Overworld, Nether and End terrain, carvers, structures and placed features. Cache data is separated by dimension.
- Format-5/6 caches remain readable alongside format-8 pages.

## Current differences and gaps

- Detailed 2-block volume rendering is limited to 8/16/24 chunks; the outer ring uses coarse 4-block 3D volumes where captured data exists, with surface-only fallback for uncaptured chunks.
- Sparse material overrides are capped at 16,384 per chunk; non-cube models are approximated by cubes.
- Loaded block edits refresh by interval (60 seconds by default), not instantly. Multiplayer unseen terrain is unavailable without server support.
- No saved-region importer, persistent multi-tier GPU mesh hierarchy, exact fog blend, animated/translucent distant fluids, block-entity LOD or live entities.
- No Java 25 build, target launcher/device test, all-dimension visual test or benchmark has been completed.

## Honest status

RC11 improves mixed-material survival detail and documents dimension-generic sampling. It does not establish parity with Voxy/Distant Horizons and is not yet validated on the target mobile renderer.
