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
| <a id="light"></a>offset 25 | light | `data` | V | 45 bytes: the colours of three lights by channel (red of lights 1, 2, 3, then green, then blue; s16, 4096 = 1), their directions by light (x, y, z; s16), the ambient colour (3 bytes), the two background colours (3 bytes each). See the behaviour below. |
| <a id="tiles"></a>offset 26 | tiles | `data` | V | Width, depth, then 2 x 256 tile records of 8 bytes (struct BattleTileRecord), index x + y * width, the ground level first (BattleMap_LoadTiles). |
| <a id="page_changes"></a>offset 27 | page_changes | `20 bytes x 32` | V | 640 bytes: 32 records command 27 copies into 32 task records (six 16-bit numbers, a mode byte at +14 of each). 20 bytes: places and sizes in the original picture, the type at +14, pictures at +15, frames a picture at +17 (PaletteAnim_StepRecords). Event instruction 0x55 starts one by its number. |
| <a id="second_palettes"></a>offset 28 | second_palettes | `u16[256]` | V | 512 bytes, copied by command 28: the rows palette animations take. |
| <a id="colour_rows"></a>offset 31 | colour_rows | `data` | V | 512 bytes, handed to ClutBank_CopyRow by command 31. |
| <a id="motions"></a>offset 35 | motions | `data` | V | How layers 1 to 8 move (behaviour MapLayerMotions): blocks that begin with a kind and a count, up to a kind of 0 (MapBlock_ReadMotions). 1 = 128 poses of 80 bytes (the places of the last 32 are points for effects: MapPiecesHavePointsForEffects), 2 = the steps (8 motions x 8 layers x 16 steps of 4 bytes), 3 = 4 bytes a layer, the first the layer it hangs on. |
| <a id="layer_polygons"></a>offset 36..43 | layer_polygons | `data` | V | The polygons of layers 1 to 8, the pieces the motions move: commands 36 to 43 hand them to MapBlock_ApplyLayerCommand. |
| <a id="visibility"></a>offset 44 | visibility | `data` | V | 4096 bytes. From +896 on, one word for each of 360 textured triangles and 512 textured quads of the base polygons: the hidden views, in the bits MapMesh_DrawTexturedTriangles tests (sub_1402555A0). |

## Behavior

- V: commands 46, 47 and 48 of MapBlock_RunCommand run the file: offset number n (16 to 48) is run as command n with the data behind it.
- V: command 25 copies the light record, then sets its three light colours to 0 and its ambient colour to 127, 127, 127 (0 on maps 105 to 114) in that copy. Command 50 then sets the running light from the copy at the end of the load (SceneLight_SetLights, SceneLight_SetAmbient), with no light colour above 0x2000 and an ambient of its own on maps 26 and 127; the background is the variation's, where it has one.
- V: the two background colours of the record count wherever the map's variation (NxdDataMapRow, variations) has -1 for its background: the picture behind the map is then that of the file for the running arrangement, weather and time of day. V (data): 82 maps have such a variation; on 27 of them the colours differ between the files, most of all between day and night. Seen live 2026-12-16: maps 105 and 62 are black behind the map this way.
- V: maps 105 to 114, the floors of the Deep Dungeon, get lighter with the crystals on them: 0, 1, 2, 3 or 4 and more give an ambient of 0, 16, 32, 64 or 127 (DeepDungeon_StartLightChange).
- V: while such a change runs (dword_142FCF860 is 1) command 25 sets that ambient on any map the mode is fought on; at the load of a battle it is 0 on maps 105 to 114 only, 127 on the others, whatever variable 112 still holds from the fight before.
- V (data): the offsets set in the stock files, by how many files set them: 16 (562), 17 (1920), 25 (2339), 26 (732), 27 (379), 28 (303), 31 (340), 35 (128), 36 to 43 (72 down to 1), 44 (622); no other is used.
- V: with an HD model the offsets 16, 17, 28, 31, 36 to 43 (but for being set) and 44 change nothing: the model gives the faces, their pictures and views. V (seen live 2026-12-16): map 38 with these and its texture pages blanked looks the same from four sides.
- V (data): 732 tile grids, 174,388 tiles. Width x depth is at most 256. The grids of a map for its arrangements may differ in size: map 11 is 7 x 13 tiles, and 7 x 8 in its arrangements 1 and 3.

## Referenced by

- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [MapLayerMotions](../behaviors/MapLayerMotions.md), [MapLightFormula](../behaviors/MapLightFormula.md), [MapPiecesHavePointsForEffects](../behaviors/MapPiecesHavePointsForEffects.md)

## Open questions

None recorded.
