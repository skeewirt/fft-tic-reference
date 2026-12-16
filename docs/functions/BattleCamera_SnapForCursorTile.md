# BattleCamera_SnapForCursorTile

- **Address:** `0x140202360`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleCamera_SnapForCursorTile(void)`
- **Callers:** sub_1401EE9B4, sub_1401EF0D8
- **Callees:** BattleMap_GetTileRecord, sub_1402022FC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The same choice for the cursor's tile, written into the camera at once.

## Behavior

- V: tests the same bits of the tile's byte 7 as BattleCamera_TurnForTile, then brings the yaw into 0..4095 and stores it as the camera's present yaw.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Open questions

None recorded.
