# BattleCamera_TurnForTile

- **Address:** `0x140202208`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleCamera_TurnForTile(unsigned char *unit)`
- **Callers:** Deployment_MoveCursorToFreeCell, sub_1401F128C, sub_1401F16F4, sub_1401F22D0, sub_14020119C, sub_140202864
- **Callees:** BattleMap_GetTileRecord, sub_140200588

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns the battle camera when the tile of a unit (or of the cursor) cannot be seen from where the camera is.

## Behavior

- V: without a unit the tile is the cursor's.
- V: the tile's byte 7 says from which of the four camera corners it is hidden: the low half for a camera pitch of at most 375, the high half above that. The present corner is (-yaw >> 10) & 3.
- V: nothing happens when the present corner's bit is clear. Otherwise the camera turns by 1024 or -1024 to a neighbouring corner whose bit is clear, else by 2048; with all four bits set it stays.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Called by: [BattleTurn_ReturnToMenu](BattleTurn_ReturnToMenu.md), [Deployment_MoveCursorToFreeCell](Deployment_MoveCursorToFreeCell.md)

## Open questions

None recorded.
