# Scenario_CheckBattleRecord

- **Address:** `0x14020DFA8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Scenario_CheckBattleRecord(void)`
- **Callers:** sub_140210AF0
- **Callees:** sub_140207880

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the scenario setup record of the current event and lets the battle set-up continue only for a battle record.

## Behavior

- V: linear search of up to 887 records (24 bytes) of the scenario setup table (0x1408ECAB0) by the 16-bit event number; 0 ends the search.
- V: a record whose byte +0x14 is not 0x80, or no record, sets the battle state to 59.
- V: otherwise links two entries for the current slot into a list and advances a counter; at 30 the state is set to 59 too.
- V (read 2026-12-08): its one caller runs it in battle state 94, which sub_1402077BC sets when the battle scene is left with reason 1 (reasons 5 and 8 give states 96 and 95, any other state 59 at once). It looks up the record of g_LoadedEventNumber: byte +20 exactly 0x80 runs a 30-frame fade (word_140C757A8 counted by dword_1407829D4) before state 59, anything else (or no record) sets 59 at once; state 59 ends the battle scene's frame loop.

## Referenced by

- Observed behaviours: [ScenarioSetupRecordFeedsTheBattleSceneVariables](../behaviors/ScenarioSetupRecordFeedsTheBattleSceneVariables.md), [ScenarioSetupRowReaders](../behaviors/ScenarioSetupRowReaders.md), [ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture](../behaviors/ScenarioWordLinksRecordsByATenBitKeyAndLivesInTheBattleCapture.md)
- Reads tables: [ScenarioSetup](../tables/ScenarioSetup.md)

## Notes

Read: the search and the state checks; the list entries are not identified.

## Open questions

?: what battle state 59 is; what the linked entries are.
