# BattleMapHoldsTwoLevelsOf256Tiles

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleMap_LoadTiles](../functions/BattleMap_LoadTiles.md), [BattleMap_GetTileRecord](../functions/BattleMap_GetTileRecord.md), [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [Unit_MouseHitTest](../functions/Unit_MouseHitTest.md), [Battle_SaveCapture](../functions/Battle_SaveCapture.md), [g_BattleTileTable](../globals/g_BattleTileTable.md), [g_BattleMapSize](../globals/g_BattleMapSize.md), [g_BattleRangeMarks](../globals/g_BattleRangeMarks.md), [g_MoveTileFlags](../globals/g_MoveTileFlags.md), [MapResourceFile](../formats/MapResourceFile.md), [MapMeshFile](../formats/MapMeshFile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A battle map has room for 256 tiles a level: the tile table, the tables beside it and the index all count so. Width and depth are free within that for play, but not for the battle AI.

## Behavior

- V: a tile's number is x + y * width + 256 * level, worked out in place nearly everywhere: 77 functions address g_BattleTileTable (160 instructions) and 76 read g_BattleMapSize (141).
- V: tables of the same count: g_BattleTileTable (512 records of 8 bytes), g_BattleRangeMarks (512 of 5 bytes, 16 more for units), g_MoveTileFlags (512 bytes), the marks of the tile overlay (512 of 12 bytes in the panel controller, g_GameUIManager +368), 512 flag bytes of the tile mark object (+248), and arrays of 512 on the stack of TileOverlay_Rebuild, Unit_MouseHitTest, sub_14027DDB8 and sub_14027E5D4.
- V: a highlight square of the HD model names its tile in one word: 8 bits x, 7 bits y, 1 bit level. A map could not be deeper than 128 by that word, whatever the tables held.
- V: a battle in progress is kept with the whole tile table (4,096 bytes), the flags (512) and the AI's block (6,608) at fixed places (Battle_SaveCapture, Battle_RestoreCapture).
- V: a tile is x, y and level in bytes in unit records, actions and event instructions; the instructions 0x3F and 0x40 read x and y with a sign. The hidden treasures of a map (g_MapMoveFindTable) have 4 bits each for x and y: 0 to 15.
- V (data): the widest stock grid is map 55's, 17 x 9; the deepest are those of maps 39 and 76, 18; the largest is map 125's, 16 x 16.
- V (seen live 2026-12-17): a battle on a grid of 18 x 13 tiles: the cursor, the move range and a walk to x 17 work as on any other map.

## Open questions

None recorded.
