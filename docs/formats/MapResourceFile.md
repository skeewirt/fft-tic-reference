# MapResourceFile

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [MapBlock_RunCommand](../functions/MapBlock_RunCommand.md), [BattleMap_LoadTiles](../functions/BattleMap_LoadTiles.md), [MapBlock_LoadStateFile](../functions/MapBlock_LoadStateFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One resource file of a battle map: 49 offsets and the data behind those that are set. A file holds only what changes in its state.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="offsets"></a>+0 | offsets | `u32[49]` | V | Byte offsets from the file's start, 0 = not here. The entries below are offset number n, at +4 n. |
| <a id="base_polygons"></a>offset 16 | base_polygons | `data` | V | The map's own polygons in the original form: command 16 clears the polygon counts and hands it to MapBlock_ApplyLayerCommand as layer 0. |
| <a id="palettes"></a>offset 17 | palettes | `u16[16][16]` | V | 512 bytes, copied by command 17. |
| <a id="light"></a>offset 25 | light | `data` | V | 45 bytes: three light colours (3 x s16 each), three directions (3 x s16 each), the ambient colour (3 bytes), the two background colours (3 bytes each). See the behaviour below: the colours and the ambient are not used. |
| <a id="tiles"></a>offset 26 | tiles | `data` | V | Width, depth, then 2 x 256 tile records of 8 bytes (struct BattleTileRecord), index x + y * width, the ground level first (BattleMap_LoadTiles). |
| <a id="page_changes"></a>offset 27 | page_changes | `20 bytes x 32` | V | 640 bytes: 32 records command 27 copies into 32 task records (six 16-bit numbers, a mode byte at +14 of each). Meaning ?. |
| <a id="second_palettes"></a>offset 28 | second_palettes | `u16[256]` | V | 512 bytes, copied by command 28. Use ?. |
| <a id="colour_rows"></a>offset 31 | colour_rows | `data` | V | 512 bytes, handed to ClutBank_CopyRow by command 31. |
| <a id="motions"></a>offset 35 | motions | `data` | V | Blocks with a type: 1 = key frames of 80 bytes, 2 = the 8 x 8 sequences of 16 dwords that play them, 3 = the starting state of each layer; a type of 0 ends them (sub_14025080C). |
| <a id="layer_polygons"></a>offset 36..43 | layer_polygons | `data` | V | The polygons of layers 1 to 8, the pieces the motions move: commands 36 to 43 hand them to MapBlock_ApplyLayerCommand. |
| <a id="visibility"></a>offset 44 | visibility | `data` | V | 4096 bytes. From +896 on, one word for each of 360 textured triangles and 512 textured quads of the base polygons: the hidden views, in the bits MapMesh_DrawTexturedTriangles tests (sub_1402555A0). |

## Behavior

- V: commands 46, 47 and 48 of MapBlock_RunCommand run the file: offset number n (16 to 48) is run as command n with the data behind it.
- V: command 25 copies the light record, then sets its three light colours to 0 and its ambient colour to 127, 127, 127 (0 on maps 105 to 114), whatever the file says. With a flag set, variable 112 picks another fixed ambient. Of the record only the two background colours reach the scene, and only where the Map row's own are above 255 (MapBackgroundColourPairOverride).
- V (data): the offsets set in the stock files, by how many files set them: 16 (562), 17 (1920), 25 (2339), 26 (732), 27 (379), 28 (303), 31 (340), 35 (128), 36 to 43 (72 down to 1), 44 (622); no other is used.
- V (data): 732 tile grids, 174,388 tiles. Width x depth is at most 256.

## Open questions

? what offsets 27, 28 and 31 do on screen.
