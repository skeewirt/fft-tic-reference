# MapBlock_TestCondition

- **Address:** `0x1402509A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapBlock_TestCondition(char op, short wanted, short state)`
- **Callers:** MapBlock_LoadTask, MapBlock_StepCommand, MapBlock_LoadStateFile
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Compares the scene's state word with the one a map block record names.

## Behavior

- V: op 1 = equal, 2 = the state is below the wanted value, 3 = the state is above it, both as signed 16-bit numbers; any other op is never true.

## Referenced by

- Called by: [MapBlock_LoadStateFile](MapBlock_LoadStateFile.md), [MapBlock_LoadTask](MapBlock_LoadTask.md), [MapBlock_StepCommand](MapBlock_StepCommand.md)

## Open questions

None recorded.
