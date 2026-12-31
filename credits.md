# Swarajya art and runtime credits

The playable scout, captain, dialogue and shared terrain are fictional. The fort is an original composite made for the levels. It does not reproduce any individual fort to scale.

## 3D assets

- The scout, captain and patrol officers use a custom skinned outfit and an adapted [Mixamo Xbot skeleton and animation clips](https://github.com/mrdoob/three.js/blob/dev/examples/models/gltf/Xbot.glb). Idle, walk, run, agreement and head shake use the imported motion data. Mounted poses, attacks and guards are procedural. Distant infantry use a simplified instanced model.
- Facial color and normal maps use the head UV region of Mindfront’s Aksel skin from the [MakeHuman CC0 male skin pack](https://static.makehumancommunity.org/assets/assetpacks/skins02.html).
- The gatehouse and cliffside defensive walls take inspiration from the [Maharashtra Tourism fort guide](https://www.maharashtratourism.gov.in/wp-content/uploads/2024/08/MH-Leaflet-Forts-Slides.pdf) and [UNESCO’s Maratha Military Landscapes](https://whc.unesco.org/en/list/1739/). The gate, bastions and stairway are custom geometry.

- [MakeHuman HM08 human base mesh](https://github.com/makehumancommunity/makehuman/blob/master/makehuman/data/3dobjs/base.obj), CC0. The head and neck were extracted, resized and fitted with custom hair, eyes and headwear. Credit to Data Collection AB, Joel Palmius and Jonas Hauquier.
- [Horse.glb from the Three.js examples](https://github.com/mrdoob/three.js/blob/dev/examples/models/gltf/Horse.glb), originally from the ROME project. The game subdivides the mesh and gallop morph targets, adjusts the standing pose and adds tack. Confirm redistribution terms before a commercial release.
- [Poly Haven](https://polyhaven.com/license/en), CC0. The grass and shrub meshes are adapted from [Grass Medium 01](https://polyhaven.com/a/grass_medium_01) and [Shrub 02](https://polyhaven.com/a/shrub_02). The tree canopies use two offline renders of the [Island Tree 01](https://polyhaven.com/a/island_tree_01) model on intersecting planes with wind animation.
- Poly Haven materials include [Stone Wall 03](https://polyhaven.com/a/stone_wall_03), [Stony Dirt Path](https://polyhaven.com/a/stony_dirt_path), [Grass Ground](https://polyhaven.com/a/grass_ground), [Rocky Terrain 02](https://polyhaven.com/a/rocky_terrain_02), [Bark Brown 02](https://polyhaven.com/a/bark_brown_02), [Brown Leather](https://polyhaven.com/a/brown_leather), [Denim Fabric 04](https://polyhaven.com/a/denim_fabric_04) and [Qwantani Sunset Pure Sky](https://polyhaven.com/a/qwantani_sunset_puresky). Materials are resampled, compressed and tinted in engine.
- [Three.js](https://threejs.org) r170. The MIT license is included in the standalone HTML.

## Running and rebuilding

Open Swarajya.html in a WebGL 2 desktop browser. The embedded art pack works without network access. Browser speech depends on locally installed voices.

The project includes art/pack.json, art/rig.json and art/trees.json, so rebuilding does not require downloading the source scans. Run npm ci, then node build.cjs. With Chrome installed, run node verify.cjs for the simulated campaign and mounted battle, node check.cjs play for screenshots, and node shots.cjs for close-up pose and gate checks.

