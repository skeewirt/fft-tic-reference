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
| <a id="mesh"></a>offset 16 | mesh | `data` | I | The original polygons of the map (the Enhanced graphics draw the HD mesh instead). |
| <a id="palettes"></a>offset 17 | palettes | `u16[16][16]` | V | 512 bytes. |
| <a id="light"></a>offset 25 | light | `data` | V | 45 bytes: three light colours (3 x s16), three directions (3 x s16), the ambient colour (3 bytes), the two background colours (3 bytes each). |
| <a id="tiles"></a>offset 26 | tiles | `data` | V | Width, depth, then 2 x 256 tile records of 8 bytes (struct BattleTileRecord), index x + y * width, the ground level first. |
| <a id="mesh_animation"></a>offset 35 | mesh_animation | `data` | I | The moving pieces' motions. |
| <a id="moving_pieces"></a>offset 36..43 | moving_pieces | `data` | I | Up to eight animated meshes. |
| <a id="visibility"></a>offset 44 | visibility | `data` | I | 4096 bytes, the hidden views of the original polygons. |

## Behavior

- V (data): the offsets set in the stock files, by how many files set them: 16 (562), 17 (1920), 25 (2339), 26 (732), 27 (379), 28 (303), 31 (340), 35 (128), 36 to 43 (72 down to 1), 44 (622); no other is used.
- V (data): 732 tile grids, 174,388 tiles. Width x depth is at most 256.

## Open questions

? offsets 27 (640 bytes), 28 and 31 (512 bytes each).
