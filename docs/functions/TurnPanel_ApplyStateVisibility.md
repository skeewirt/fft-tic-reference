# TurnPanel_ApplyStateVisibility

- **Address:** `0x1402109B0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TurnPanel_ApplyStateVisibility(void)`
- **Callers:** not recorded
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows or hides the turn panel for the current battle state.

## Behavior

- V: row byte +0x11 (column shows_turn_panel): scale 1 or 0 on the turn-panel addon's first component (agent [[qword_143CD9DA8 + 16] + 64] -> +64) and the visible byte +416 of the addon at agent +72.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Observed behaviours: [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md)

## Open questions

None recorded.
