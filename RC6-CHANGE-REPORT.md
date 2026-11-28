# HorizonLite 1.0.0-rc6 change report

- Added the first-run Control Center and `L` keybind.
- Added Hızlı yükleme and Mobil dengeli performance profiles.
- Added an incremental ore survey for coal, iron, copper, gold, redstone, lapis, diamond, emerald, quartz and ancient debris.
- The ore survey reads only client-loaded chunks, processes four vertical sample columns per client tick, and caps stored summaries at 4,096 chunks.
- Added live UI/HUD metrics for actual LOD cache state and ore-scan sample hits.
- RC6 geometry remained surface-heightfield-only. It did not yet contain cave/underground voxel rendering; the first coarse 3D layer arrived in RC7.
- Pure-Java and static source checks passed in the RC6 preparation step. No Java 25 Gradle build or target Android runtime test was claimed.
