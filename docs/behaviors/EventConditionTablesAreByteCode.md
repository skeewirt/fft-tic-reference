# EventConditionTablesAreByteCode

- **Kind:** observed behaviour
- **Scope:** engine (EnhancedBattleEvent, EnhancedWorldEvent)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md), [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md), [WorldMap_RunSettlementActions](../functions/WorldMap_RunSettlementActions.md), [BattleTriggerConditionOpcodes](../registries/BattleTriggerConditionOpcodes.md), [SettlementConditionOpcodes](../registries/SettlementConditionOpcodes.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Both condition tables are byte-code built from rows: a row is one word (the opcode) plus the argument columns that opcode uses; an entry is an AND chain that ends at the first false test or at an action.

## Behavior

- V: columns the opcode does not use are ignored, so stock rows that carry values in unused columns (battle opcode 39 rows; the world opcode 31 row's event_var = 92; opcode 4 rows' values[0]) have no effect.
- V: in the settlement table a missing required argument (opcode 1 with event_var 0 or no values, opcode 41 with user_situation 0, opcodes 32..36 and 42 with town 47) makes the whole evaluation of that town return 0, not only the entry.
- V: in the battle table the zero argument columns are left out when the words are built, so the scan's step (argument count + 1) can fall out of step with the rows; a non-zero CharaControlId key without a row makes the builder read byte 8 of a null pointer.

## Open questions

None recorded.
