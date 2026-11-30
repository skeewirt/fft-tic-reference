# BattleLoad_StepFresh

- **Address:** `0x1403044EC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int BattleLoad_StepFresh(int a1, int a2, int a3, char *a4)`
- **Callers:** sub_14020E0CC, sub_140210AF0
- **Callees:** Battle_BuildRosterTeam, Battle_TurnEngine, CharaPalette_ReloadForShape, SceneVar_Read, BattleEntry_LoadFile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

State machine of one battle scene load: prepares, builds the roster queue, loads every queued look through CharaPalette_ReloadForShape and starts the battle turn engine.

## Behavior

- V: state 0 clears the queue count (dword_141856720 = 0); state 7 steps CharaPalette_ReloadForShape until it stops returning 2 and moves on when it returns 0; state 8 calls Battle_BuildRosterTeam on the table at 0x14078DE38 with the flag 0.
- V: state 12 sets the load flags, calls Battle_TurnEngine(1) and returns 13.

## State touched

- Calls: [Battle_BuildRosterTeam](Battle_BuildRosterTeam.md), [Battle_TurnEngine](Battle_TurnEngine.md), [CharaPalette_ReloadForShape](CharaPalette_ReloadForShape.md), [SceneVar_Read](SceneVar_Read.md), [BattleEntry_LoadFile](BattleEntry_LoadFile.md)

## Referenced by

- Appears in flows: [ScriptedBattleUnitsFromEntries](../flows/ScriptedBattleUnitsFromEntries.md)
- Observed behaviours: [BattleMapIdPathsAndTheirWidths](../behaviors/BattleMapIdPathsAndTheirWidths.md), [ScenarioSetupRecordFeedsTheBattleSceneVariables](../behaviors/ScenarioSetupRecordFeedsTheBattleSceneVariables.md)

## Notes

Only the states that touch the look queue were read. The name is the address because the purpose is a guess from its states (I: a battle scene load).

## Open questions

? which scene starts this and not sub_14030476C.
