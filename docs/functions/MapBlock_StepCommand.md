# MapBlock_StepCommand

- **Address:** `0x1402514E0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned char MapBlock_StepCommand(void *a1, unsigned char *record)`
- **Callers:** MapBlock_LoadTask
- **Callees:** SceneVar_Read, MapBlock_TestCondition, MapBlock_RunCommand

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one command record of the map block when its condition holds, and moves on to the next.

## Behavior

- V: command kinds 0x85, 0x86 and 0x88..0x8B run without a condition; every other kind only when MapBlock_TestCondition accepts the record's operator (+4) and value (+2) against the state word built from the record's variable (+0), weather (35) and night (36).
- V: the record's byte +8 is added to the command position and returned: how many bytes to advance.
- V: so every weather command of a block runs, whatever state it names, and the last one holds. V (data): only map 17 has both 133 and 134; its last is 133, no weather.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [MapBlock_TestCondition](MapBlock_TestCondition.md), [MapBlock_RunCommand](MapBlock_RunCommand.md)

## Referenced by

- Called by: [MapBlock_LoadTask](MapBlock_LoadTask.md)
- Reads file formats: [MapBlock](../formats/MapBlock.md)

## Open questions

None recorded.
