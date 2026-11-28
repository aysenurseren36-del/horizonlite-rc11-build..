# Modrinth release handoff — HorizonLite 1.0.0-rc11

Suggested channel: **Alpha**. Suggested version name: `1.0.0-rc11`.

- Minecraft: 26.1.2
- Loader: Fabric
- Java: 25
- Project type: client-side terrain LOD source candidate
- Intended focus: survival terrain, villages/structures, caves, narrow passages, ores, trees, and dimension-generic Overworld/Nether/End data
- Live entity rendering: intentionally out of scope

JAR name after a successful build: `horizonlite-lod-1.0.0-rc11.jar`.

Before release, run the repository workflow using JDK 25 and Gradle 9.6.1, launch the JAR in Minecraft 26.1.2, test single-player FEATURES generation and structure/cave capture, then test on Zalith Launcher 2 + MobileGlues + Mali-G52. Check storage growth, RAM, frame time, device temperature and world-save safety.

RC11 adds nearest-first pending generation, tree-canopy retention in both capture paths, crossed silhouettes for tagged plants with empty outline shapes, and a four-slice invisible-fluid fill approximation. It has passing pure-Java source/storage validation but no completed Fabric build, JAR, game launch, three-dimension visual test, Android test, GPU validation or benchmark. Detailed 2-block 3D geometry remains limited to 8/16/24 chunks; farther captured chunks use a coarser 4-block 3D volume through the configured radius. Sparse material overrides improve mixed cells, but baked block models remain approximations. Loaded world edits refresh on an interval, not instantly. Do not describe this build as stable or Voxy/Distant Horizons-equivalent.
