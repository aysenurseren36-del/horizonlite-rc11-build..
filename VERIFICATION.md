# Verification — HorizonLite 1.0.0-rc11

- `python3 tools/validate_project.py` passed in the current workspace after the RC11 changes.
- Pure-Java tests cover surface mip reducers, UV round-trip, immutable arrays, page coordinate boundaries, individual occupancy bits, one-block passage preservation, sparse sub-block material lookup, quarter-block geometry, crossed plant silhouettes, four-slice fluid fill, format-8 material/shape round-trip, format-7 backward compatibility, and format-5/6 legacy volume compatibility.
- English and Turkish locale JSON files parse successfully.
- Static source checks cover the FEATURES-stage hand-off of occupancy and individual block states, nearest-first pending generation, canopy retention for both capture paths, sparse per-block renderer materials and partial-shape sub-voxel meshing, dimension-keyed cache path, and stale loaded-chunk volume refresh.

## Not run

- No Java 25 / Gradle 9.6.1 Fabric/Loom build. Available toolchain is OpenJDK 21; Gradle is absent.
- No compiled JAR, Minecraft launch, visual verification in Overworld/Nether/End, target Android/Zalith/MobileGlues/Mali-G52 run, GPU inspection, FPS/RAM/thermal benchmark, or cross-mod/shader compatibility test.
- Passing pure-Java tests does not prove Minecraft API compatibility or working in-game visuals.
