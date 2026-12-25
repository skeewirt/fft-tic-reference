# g_BattleMenuCursorMemory

- **Kind:** global
- **Address:** `0x1408BA0D0`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `battle ui`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

17 bytes per unit slot, room for exactly 21 (357 bytes; the window rectangle word_1408BA238 follows): the last cursor row of the battle command menu of each unit (written by BattleCommand_StoreCursorRow and BattleCommand_CommitCursor; byte +2 also read and written by sub_1402EB408)

## Referenced by

- Observed behaviours: [BattleMenuCursorDefaultsReading](../behaviors/BattleMenuCursorDefaultsReading.md), [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md)
- Written by: [BattleCommand_CommitCursor](../functions/BattleCommand_CommitCursor.md), [BattleCommand_StoreCursorRow](../functions/BattleCommand_StoreCursorRow.md)

## Open questions

None recorded.
