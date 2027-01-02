# TileNumberLevelEntersThreeWays

- **Kind:** observed behaviour
- **Scope:** engine (battle map size)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [g_BattleTileTable](../globals/g_BattleTileTable.md), [g_BattleRangeMarks](../globals/g_BattleRangeMarks.md), [g_BattleMapSize](../globals/g_BattleMapSize.md), [Knockback_PickLandingLayer](../functions/Knockback_PickLandingLayer.md), [BattleMap_LoadTiles](../functions/BattleMap_LoadTiles.md), [TileOverlay_TileHasMark](../functions/TileOverlay_TileHasMark.md), [BattleRange_PickRandomTile](../functions/BattleRange_PickRandomTile.md), [RangeMarks_PickRandomHighest](../functions/RangeMarks_PickRandomHighest.md), [TileOverlay_SetMarkBit](../functions/TileOverlay_SetMarkBit.md), [CursorTile_ProjectToScreen](../functions/CursorTile_ProjectToScreen.md), [TileOverlay_Rebuild](../functions/TileOverlay_Rebuild.md), [TileOverlay_RefreshMarks](../functions/TileOverlay_RefreshMarks.md), [TileOverlay_Update](../functions/TileOverlay_Update.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Outside the range and move builders and the AI, the level of a tile enters its number or address in three ways: a shift by 8, the upper half named in a displacement (+0x800 bytes), or a test against 0x100. Whole-table walks stop at 0x200 tiles or 0x1000 bytes, and a few places keep a tile number in 16 or 8 bits.

## Behavior

- V: a shift left by 8 of the level (from bit 7 of a unit's +0x51, or a level byte) in 35 places of 28 functions, among them BattleMap_GetTileRecord, BattleMap_GetTileField, Unit_SetTile, Battle_IsTileOccupied, Formula_KnockbackCalc, EventScript_Run (instructions on a tile) and sub_1401EF0D8 (a tile number handed to TileOverlay_SetMarkBit); one shift right reads the level back (BattleRange_PickRandomTile, tile / 256).
- V: the upper half named in a displacement off a register holding the table's address: Knockback_PickLandingLayer (+0x802 .. +0x806) and sub_14030D3F0 (+0x806); BattleMap_LoadTiles writes map 52's fixed tiles of the upper level at fixed addresses.
- V: walks over the whole table: TileOverlay_Update, Deployment_Start, Deployment_Finish, Battle_TimelineFocusCamera, sub_1400D9CA8, BattleTarget_Begin (bound 0x200 tiles or 0x1000 bytes), RangeMarks_PickRandomHighest and BattleRange_PickRandomTile (up to the table's end address, and to entry 512 of the range marks).
- V: a tile number with its level is kept in 16 bits by the tile cursor (sub_140264150, CursorTile_ProjectToScreen) and the overlay (TileOverlay_Rebuild, TileOverlay_RefreshMarks); TileOverlay_TileHasMark and BattleRange_PickRandomTile take x and y from its low byte.
- V: the two dwords right after the 512 records (dword_140D8ECB0, used by MapBlock_LoadTask; dword_140D8ECB4, by the map mesh code) are not tile records.
- V: elsewhere the width and depth are read as bytes and what is built from them stays in 32 bits; effects place themselves with 14 x width in 16-bit numbers (at most 3,570).

## Open questions

None recorded.
