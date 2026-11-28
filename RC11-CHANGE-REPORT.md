# HorizonLite 1.0.0-rc11 change report

## Implemented in this source candidate

- **Nearest-first survival generation:** pending integrated-server chunk coordinates are sorted by squared distance from the player's current chunk after every recenter. Already in-flight requests are left unchanged, and the existing de-duplication/cancellation lifecycle is retained.
- **Forest silhouettes:** both the generated-chunk surface sampler and the loaded-client-chunk sampler skip only actual air above the selected surface block. Leaf/log canopy silhouettes are no longer stripped to bare ground by the old filter.
- **Crossed-plant fallback:** vanilla-tagged flowers, crops and saplings whose outline shape is empty receive a two-plane 4×4×4 mask rather than a false full-cube approximation.
- **Fluid fill approximation:** invisible fluid block states use a four-slice vertical fill mask. Very shallow fill retains only the lowest slice instead of becoming a full cube. Waterlogged solid blocks keep their own block material/shape path.
- **Regression coverage:** the offline validator now tests crossed-plant mask population, half-height and shallow fluid fill, full-height fluid, nearest-first ordering invariants and the corresponding canopy capture paths.
- **Versioning:** release identifiers and build output labels advance to `1.0.0-rc11`. Storage remains format 8; no format bump is needed for these code-path changes.

## Research findings and deliberate deferrals

Fabric's modern renderer separates world-data extraction from drawing. Its Renderer API provides `FabricBlockStateModel.emitQuads(...)` and a `QuadEmitter` interface for receiving actual model quads; this is the appropriate direction for replacing generic outline-shape approximations with baked-model geometry. However, a correct integration must capture on the client/model side, account for model transforms, face culling, atlas sprite/material data, block tint and render layers, then persist a bounded representation for the asynchronous LOD mesh. The current FEATURES worldgen sampler can run on the integrated-server path, so it cannot simply call client renderer model APIs. This larger change is deferred rather than adding an uncompiled renderer hook.

Useful API references consulted:
- Fabric renderer pipeline concepts: https://docs.fabricmc.net/develop/rendering/world
- Fabric API `Renderer`: https://maven.fabricmc.net/docs/fabric-api-0.146.1+26.1.2/net/fabricmc/fabric/api/client/renderer/v1/Renderer.html
- Fabric API `QuadEmitter`: https://maven.fabricmc.net/docs/fabric-api-0.146.1+26.1.2/net/fabricmc/fabric/api/client/renderer/v1/mesh/QuadEmitter.html
- Fabric API `FabricBlockStateModel`: https://maven.fabricmc.net/docs/fabric-api-0.142.3+26.1/net/fabricmc/fabric/api/client/renderer/v1/model/FabricBlockStateModel.html

Those API pages establish the model-emission approach, not compatibility of an unimplemented integration with this project's pinned Fabric API 0.155.3+26.1.2.

## Remaining important gaps

- Exact baked-model geometry is not implemented. Torches, rails, cross-models outside the explicit flower/crop/sapling tags, custom models, rotations and model UVs can still be approximated incorrectly.
- Fluid animation, current/flow direction and exact translucent blending are not represented by the distant volume.
- Structures are sampled from chunks at FEATURES stage, but boundary-spanning generation/capture ordering and every structure type have not been visually verified.
- Loaded edits refresh on an interval; multiplayer unseen-terrain import/server feed is not implemented.
- No Java 25 + Gradle 9.6.1 Fabric build, JAR, Minecraft launch, Overworld/Nether/End visual pass or Zalith/MobileGlues/Mali-G52 benchmark was run in this environment.

## Verification performed

`python3 tools/validate_project.py` passed. It compiles and runs the pure-Java data/mip/storage test harness with the available OpenJDK 21 and performs source-invariant checks. It does not compile Minecraft/Fabric-linked classes and does not prove runtime compatibility.
