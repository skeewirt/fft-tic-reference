# g_BattleTriggerChainCount

- **Kind:** global
- **Address:** `0x140D407CC`
- **Area:** [Event system](../areas/event-system.md)
- **Type:** `u16`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Set while the battle's trigger rows are to be checked: the battle's end check runs SceneTransition_CheckTables only while it is non-zero, and otherwise runs the stock start / outcome tests instead.

## Behavior

- V: ScenarioSetup_ApplyRecord writes it at two sites (a store of a register it cleared, and an add in its loop over the scenario's trigger entries); I: a count of the entries (the added register's value was not read).
- V: the battle's end check sets it when it starts the defeat or the victory event; EventState_SaveRestore keeps it in the event state copy; EventScript_SkipTick, Deployment_PrepareCandidates, Scene_StartMusic and EventUnitStatus_PutBack test it against 0.
- V: while it is set, a check whose rows fire nothing returns 1 without the stock outcome test (Battle_CheckOutcome() == 0 starts event 402 only while it is 0): a battle with rows ends by its own rows (opcode 22, SideCountTest).

## Open questions

? whether it counts the entries or only marks that there are some.
