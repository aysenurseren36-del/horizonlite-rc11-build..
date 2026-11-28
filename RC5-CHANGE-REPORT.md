# RC5 source change report

## Correctness fixes

1. `LodCache.shutdown()` contained an unmatched outer `try`, which prevented the Java compiler from parsing the class. The invalid wrapper was removed while retaining the shutdown wait and interruption handling.
2. `IntegratedWorldgenQueue` kept queued/requested coordinate keys after cache hits and handled request failures. RC5 removes keys on exact-cache reuse, successful client delivery, generation failure, and rejected scheduling. Failure cleanup and in-flight decrement are coordinated on the client thread to avoid stale callbacks racing a later session.
3. Disk cache restoration previously sorted page names lexicographically before applying the RAM cap. RC5 restores pages nearest the player's chunk first, then sorts chunks inside a partially restored page by distance to the player.

## Checks run

- `python3 tools/validate_project.py` — passed. This compiles/runs the pure-Java LOD/mip/storage tests and checks project invariants.
- `python3 -m json.tool src/main/resources/fabric.mod.json` — passed.
- GitHub Actions workflow YAML parse — passed.
- ZIP integrity — passed after archive creation.
- Direct `javac` attempt of Minecraft/Fabric-linked classes is blocked because Minecraft, Fabric, and SLF4J dependencies are not installed in this workspace.

## Not claimed

- No successful Gradle/Loom build or compiled mod JAR is included. This environment has OpenJDK 21 and no Gradle; project target is Java 25.
- No Minecraft runtime or Zalith/MobileGlues/Mali-G52 device test has been performed.
- RC5 remains a textured heightfield LOD renderer, not full volumetric 3D LOD. Caves, overhangs, full vegetation/structure/entity LOD, multiplayer LOD transfer, exact fog matching, translucent/animated distant fluids, and safe `.mca` import remain unfinished.
