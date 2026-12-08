# EventScriptWordUse

- **Kind:** observed behaviour
- **Scope:** event variables 0..127 in the Enhanced event scripts
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [SceneVar_Alu](../functions/SceneVar_Alu.md), [EventScript_Run](../functions/EventScript_Run.md), [EventVariables](../registries/EventVariables.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which whole-number variables (0..127) the 560 Enhanced event scripts touch through the variable arithmetic. Most of the 128 words are never named by a script.

## Behavior

- V (census of script/enhanced/event000..560.e, 2026-12-08; 2,407 arithmetic instructions 0xB0..0xBE): as destination or source variable they name only words 0, 1, 9, 24, 40, 41, 42, 44, 48, 49, 85, 86, 87, 101, 104, 105, 110, 111, 125, 126 and 127 of 0..127.
- V: words 0 and 1 are the most used after 42 (64 and 48 times): the compare opcodes read them, and scripts load both right before each compare.
- V (seen live 2026-12-08): in an event-viewer replay of event 43, values stored into word 20 by the variable arithmetic held for the rest of the script (20 lies inside the replay lock's exempt range 0..43).
- V (code scan 2026-12-08): no call of EventVar_Read, EventVar_Write, SceneVar_Read, SceneVar_Write, EventVar_Alu or SceneVar_Alu passes a constant id from 2 to 23 or 43 (the one candidate, in Errand_RollBonusLoot, loads a loop value, not id 2).
- ?: code that indexes the variable store directly, without the accessors, was not scanned.

## Notes

Our names. Counted from the scripts' instructions with the operand-length table of the exe.

## Open questions

None recorded.
