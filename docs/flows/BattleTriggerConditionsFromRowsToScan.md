# BattleTriggerConditionsFromRowsToScan

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the EnhancedBattleEvent rows of a scenario become the battle trigger-condition words and when they are scanned.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 build"></a>1 build | [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md) | V | At every scene start, for the key at scenario record +22: each entry opens a chain (its start goes to g_BattleTriggerChainStarts), each row with a non-zero opcode appends the opcode and the argument columns that opcode uses; over 512 words it stops. |
| <a id="2 scan"></a>2 scan | [SceneTransition_CheckTables](../functions/SceneTransition_CheckTables.md) | V | Called by the event interpreter at its transition test: sets GlobalWork +108 = 0, then walks up to 16 chains, stepping by the argument count of each opcode + 1. |
| <a id="3 evaluate"></a>3 evaluate | [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md) | V | Returns 1 to go on, 0 to stop this chain, 2 when an event was started. |
| <a id="4 fire"></a>4 fire | [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md) | V | Opcodes 25 and 28 write scene variable 39 = the event number and return 2; the scan ends and returns 1. |

## Behavior

- V: a zero argument column is left out when building, so a chain whose row has a zero argument loses its alignment with the argument-count table.

## Open questions

None recorded.
