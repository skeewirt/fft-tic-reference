# TurnPanel_HandleChangeDisplay

- **Address:** `0x140210468`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TurnPanel_HandleChangeDisplay(void)`
- **Callers:** not recorded
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Handles the 'Change Display' key: cycles the turn panel's display mode in the states whose row allows it.

## Behavior

- V: row byte +0x15 (column change_display) and the action 202 (UIKeyAssign row 202: key '1', pad button 17) cycle the value at panel +66224 through 0, 1 and 2.
- V: on a change it plays sound 0x98 and sets dword_140D40590 to -1 (every unit's turn panel refilled).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Writes: [g_TurnPanelRefreshMask](../globals/g_TurnPanelRefreshMask.md)

## Referenced by

- Observed behaviours: [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md)

## Open questions

None recorded.
