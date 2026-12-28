# MessageGroup_ReadScript

- **Address:** `0x1401DEC14`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MessageGroup_ReadScript(void *manager, const uint8_t *script, int32_t offset, int64_t a4, char classic)`
- **Callers:** EventScript_Run, sub_1402BB6B0
- **Callees:** EventScript_ReadDword, EventScript_InstructionLength, sub_1401DF120, sub_1401DF1B8, sub_1401DF220

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads an event script from start to end before it runs and makes the groups of dialogue lines that share one balloon.

## Behavior

- V: called once by EventScript_Run as a script starts, after MessageGroup_Clear, with the script and the offset it starts at.
- V: steps by EventScript_InstructionLength and looks at instruction 0x10 (a new group with its line), 0x51 (a line added to the newest group of the same balloon) and 0xEB (a second line added to the group whose last line is the first); 0xDB ends the reading.
- V: the numbers are read from the instruction as they stand in the script: a number the script works out as it runs is not known here, and its line is in no group.

## State touched

- Calls: [EventScript_ReadDword](EventScript_ReadDword.md), [EventScript_InstructionLength](EventScript_InstructionLength.md), [sub_1401DF120](sub_1401DF120.md)

## Notes

Name is ours.

## Open questions

None recorded.
