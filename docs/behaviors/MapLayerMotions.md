# MapLayerMotions

- **Kind:** observed behaviour
- **Scope:** engine (moving pieces of a battle map)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [MapLayer_StepSequences](../functions/MapLayer_StepSequences.md), [MapBlock_RunCommand](../functions/MapBlock_RunCommand.md), [SceneColourPair_WriteVertexColours](../functions/SceneColourPair_WriteVertexColours.md), [MapResourceFile](../formats/MapResourceFile.md), [MapMeshFile](../formats/MapMeshFile.md), [0x54](../opcodes/README.md), [0x56](../opcodes/README.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Windmills, gates, bells and gears of a battle map are layers 1 to 8 of its model, each moved by a list of steps in the map's main resource file.

## Behavior

- V: a step is a pose number, the number of the next step and a time (u8, u8, u16). Poses and steps count from 1. The step after which a time of 0 comes ends the motion; a step that names itself runs for ever.
- V: a pose is turn x, y, z, place x, y, z and size x, y, z (s16, 4096 = a full turn and = size 1; a fourth unused number after each three), then for each of the nine the sine angle it begins and ends at and its way.
- V: the way: 1 = go to the number, 2 = change by it, with 4 = evenly, 8 = the change x sine of the angle, 16 = the change x (1 + sine). Stock uses 5 and 6 (evenly), 9 and 10 with 0 to 1024 (slower at the end) or 0 to 4096 (a swing), 17 and 18 with 3072 to 4096 (slower at the start).
- V: the turn is applied about z first, then y, then x, in the model's axes (y downward), and the piece's corners lie around its own origin in the mesh file.
- V: motion 0 runs from the load on, and its first pose is where the layer starts. A layer whose motion 0 has no step is not drawn. Event instruction 0x54 (layer, motion) copies a motion over motion 0 and starts it, 0x56 waits for its end.
- V (seen live 2026-12-16): times count sixtieths of a second (a full turn of 240 took 4 s), also while a menu waits. Motions 1 and 2 of a layer, started one after the other, opened and closed a gate.
- V: a layer can hang on another one (block 3). Its place then counts from that one, which carries it along: turn, place and size. V (seen live 2026-12-16): the HD model's faces leave this out (MapLayer_PlaceCorners): they are drawn by the layer's own numbers alone. Maps 47 (2 on 1, 4 on 3, 6 on 5, 8 on 7) and 83 (2 on 1, 3 on 2) are the ones that use it.
- V: a layer is built when the file's offset 35 + its number is set; with the HD model its faces come from the mesh file's group of that number and the counts in the file's own data are not used.
- V: the polygons of all layers share one set of buffers, each layer behind the one before it: room for 4,096 textured quads, 4,096 textured triangles and as many of each without a picture, all layers together. The mesh file holds 1,024 quads and 1,365 triangles of a kind per group. V (seen live 2026-12-16): a map of more than 3,700 textured faces in four groups drew whole.
- V (data): 14 different motion blocks. With an HD model: gates on map 6, bells on 36, windmills on 38, 40 and 103, gears on 41 and 73, cloths on 47, propellers on 53 and 55.

## Open questions

None recorded.
