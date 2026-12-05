# BattleState_AllowsMouseSelect

- **Address:** `0x1401F8618`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleState_AllowsMouseSelect(void)`
- **Callers:** Unit_MouseHitTest, sub_1400D94F8, sub_1401F7D1C, sub_140208F1C, sub_14020A744
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1402607C0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether the mouse may select a unit or tile in the current battle state.

## Behavior

- V: the GameModeTypes row of the battle state, dword +0x0C (column mouse_select): 1 -> yes; 2 -> yes when the acting unit's node (sub_1402607C0) has byte +340 bit 3.
- V: state 83 with a team manager whose +36 is not 6 or whose +1884 is above 1 -> no.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_GameModeTypesTable](../globals/g_GameModeTypesTable.md)

## Referenced by

- Called by: [TileOverlay_Update](TileOverlay_Update.md)
- Observed behaviours: [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md), [UnitPlayerControlBit](../behaviors/UnitPlayerControlBit.md)

## Notes

GameModeTypes rows are keyed by the battle state (g_BattleState), 0..105, one row per state.

## Open questions

None recorded.
