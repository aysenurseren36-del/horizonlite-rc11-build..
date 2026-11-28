# HorizonLite 1.0.0-rc11 — Survival-focused terrain LOD

**Minecraft Java 26.1.2 · Fabric · Java 25 target · vanilla block-atlas rendering path**

HorizonLite is an experimental persistent 3D terrain LOD renderer. RC11 focuses on survival exploration: villages and generated structures, caves, narrow tunnels, ore-bearing rock, trees, Nether terrain and End islands/structures. Live entities are intentionally out of scope. This is a stronger source candidate, not a verified Voxy/Distant Horizons replacement; the Java 25 game build and target Android runtime still need testing.

## What changed in RC11

- Kept RC8's 2×2×2 occupancy masks, inspecting all eight blocks in each macro-cell. Single-block air passages and narrow cave openings remain open in the detailed 3D mesh.
- Added sparse per-block material overrides. A mixed cell now retains the actual material of its occupied sub-blocks, so a diamond ore block no longer paints its neighboring stone as diamond; logs, leaves and mixed village-building materials also retain their own textures/colors. Uniform cells still use one dominant material to limit cache cost.
- Kept vanilla `ChunkStatus.FEATURES` as the single-player survival-generation path for placed features and generated structures. This is dimension-generic: start G separately while in the Overworld, Nether or End to generate/capture that dimension. Cache folders are separated by dimension.
- Bumped persistent page storage to format 8. Formats 1–7 remain readable, including RC7/RC8/RC9 caches.
- Continued interval-based refresh for edited loaded chunks (60-second default) and retained the far-field coarse 3D tier.
- Re-sorts pending integrated-server generation by distance to the player whenever the player changes chunks; already-running requests are left alone.
- Preserves tree canopy silhouettes in both loaded-chunk and generated-chunk surface samples.
- Uses crossed-plane masks for tagged flowers/crops/saplings with empty outline shapes, instead of incorrectly turning them into full cubes.
- Quantizes invisible fluid fill height into four vertical slices and keeps the material/model of waterlogged solid blocks. Animated flow and translucent water rendering are still approximate.

## LOD behavior

### Surface terrain

- Default LOD radius: 48 chunks.
- 16×16 surface height/tint samples with vanilla atlas UVs, stepped relief, cliffs, neighboring boundaries and 1/2/4/8/16 mip levels.
- The vanilla/LOD handoff follows effective Minecraft render distance plus a configurable margin.
- Loaded-chunk discovery remains deterministic; integrated-server terrain generation prioritizes the nearest pending chunks first. Distant surface samples retain tree canopies.

### 3D survival volume

- Every 2×2×2 cell stores eight separate solid/air occupancy bits.
- Fine-tier materials are exact per occupied sub-block through a dominant palette material plus sparse exceptions. This improves ore veins, tree trunks/leaves and mixed structure blocks without storing eight full material IDs for every uniform cell.
- Full 3D block geometry is rendered within 8 chunks (Balanced), 16 chunks (High), or 24 chunks (Full Detail). Beyond that inner radius, fully dense, uniform, full-cube 4×4×4-block groups merge into single 4-block cubes to save mesh cost. Any group containing air, per-block material overrides (ores/logs/leaves/mixed building materials), or partial block shapes stays at block resolution. A one-block tunnel therefore does not get filled merely because nearby rock is present.
- Non-cube outline shapes (stairs, slabs, fences, panes, trapdoors and similar vanilla blocks) are quantized to 4×4×4 sub-voxels. Tagged flowers/crops/saplings with empty outline shapes get a crossed-plane silhouette. This is still not exact baked-model quad extraction: torches, rails, custom modded models, rotations and UV layouts may differ. Shape overrides are capped at 4,096 per chunk to bound mobile mesh/storage cost. In the far 4-block tier, groups with partial shapes are not collapsed; only uniform, fully solid full-cube groups become coarse cubes. Fluid height is quantized into four layers; animation, flow direction and exact translucent blending are not reproduced.

### Overworld, Nether and End

- The capture path reads the current dimension's actual build-height range and uses vanilla chunk generation rather than a dimension-specific overworld heightmap generator.
- Overworld: terrain, caves, ores, tree/vegetation blocks, villages and structure pieces present in the FEATURES-stage chunk data.
- Nether: terrain, lava/fluids, quartz/debris-bearing blocks, vegetation and fortress/bastion pieces present in FEATURES-stage chunk data.
- End: island terrain, chorus blocks and End-city/ship pieces present in FEATURES-stage chunk data.
- G operates only on the dimension the player is currently in; run it separately in each dimension. Structures may span chunk boundaries and only appear as their corresponding chunks are generated/captured.

### Survival/world generation

- Resident client chunks: current loaded block data is sampled; later chunk loads enter the capture queue.
- **G**: single-player only. Requests vanilla `ChunkStatus.FEATURES` and captures surface plus 3D volume data. Vanilla may save generated intermediate chunks and enlarge the world save. Back up important worlds before large-radius generation.
- **O**: quick base-noise surface preview only. It creates no completed chunk and has no village, structure, tree or cave data.
- Loaded chunk edits are refreshed on the configured interval, 60 seconds by default; this is not an immediate block-update feed.
- Multiplayer only has terrain already sent and loaded by the server; there is no server-side LOD feed or `.mca` importer.

## Controls

- **H** — toggle HorizonLite LOD
- **J** — cycle Balanced / High / Full Detail
- **G** — start/stop survival terrain, structure and feature generation in the current dimension (single-player; may modify save)
- **O** — start/stop surface-only base-noise preview (single-player)
- **K** — toggle HUD
- **L** — open Control Center

Profiles: **Hızlı yükleme** prioritizes throughput; **Mobil dengeli** lowers capture/worldgen/render budgets. Actual performance depends on the device, renderer, world, memory and thermals.

## Verification and remaining work

Run:

```bash
python3 tools/validate_project.py
```

The validator compiles/runs pure-Java LOD, sparse-material, plant/fluid mask, mip and storage tests, including one-block passage preservation, format-8 material/shape override round-trip, and format-5/6/7 compatibility. It also checks source invariants and locale metadata. It does not compile Minecraft/Fabric-linked classes.

Not yet verified: Java 25 / Gradle 9.6.1 full build, compiled JAR, Minecraft 26.1.2 launch, Overworld/Nether/End visual captures, Zalith Launcher 2 + MobileGlues + Mali-G52 run, FPS/RAM/thermal performance, shader compatibility, or cross-mod compatibility. This environment currently has OpenJDK 21 and no Gradle installation. Do not treat the source candidate as a tested Android release.

## License

MIT. No Voxy or Distant Horizons source code or game assets are copied. Vanilla block-atlas sprites are read from the running game.
