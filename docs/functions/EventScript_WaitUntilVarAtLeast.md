# EventScript_WaitUntilVarAtLeast

- **Address:** `0x140242A08`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventScript_WaitUntilVarAtLeast(const uint8_t *operands)`
- **Callers:** EventScript_Run, EventSubScript_RunTask
- **Callees:** SceneVar_Read, SceneTask_WaitFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Event instruction 0x7E: waits until a variable reads at least a value.

## Behavior

- V: operand bytes 0..1 are the variable, 2..3 the threshold.
- V: for variable 87 it clears byte +21 of the record at qword_143CD9DF8, then waits frames until the dword at +16 of that record is at least the threshold (compared unsigned: -32768 waits only for byte +21) or byte +21 is set.
- V: the wait also ends on the skip and abort words.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md)

## Open questions

None recorded.
