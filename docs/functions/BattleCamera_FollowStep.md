# BattleCamera_FollowStep

- **Address:** `0x140201AF0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleCamera_FollowStep(...)`
- **Callers:** not recorded
- **Callees:** sub_140201590, sub_140201690, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the battle camera toward the cursor, with a dead zone on the screen when the battle state's row asks for it.

## Behavior

- V: with row byte +0x13 (column camera_dead_zone) set, a cursor whose projected screen position lies in x 202..310 and y 88..152 (y less the unit height) zeroes the camera step; in x 173..339 and y 72..168 it takes the slow step (sub_140201590); otherwise the double step (sub_140201690).
- V: sub_140202100 does the same without the table.
- V: the unit height used for the cursor tile is half of the look's SpriteLookAttributes byte +3 times [g_CharaRenderer + 0x240D0], shifted right 12 (a screen offset).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_GameModeTypesTable](../globals/g_GameModeTypesTable.md), [g_CameraDeadZoneEnabled](../globals/g_CameraDeadZoneEnabled.md), [g_CursorTileScreenX](../globals/g_CursorTileScreenX.md), [g_CursorTileScreenY](../globals/g_CursorTileScreenY.md)

## Referenced by

- Observed behaviours: [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md)

## Notes

dword_142E80240, set to 1 once at start by sub_1401E6E5C, gates the dead-zone test.

## Open questions

None recorded.
