# SettlementCond_DateAtMost

- **Address:** `0x14034433C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_DateAtMost(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 17)
- **Callees:** SettlementCond_ReadDateArgs

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 17: fails once today's date is after a given month and day.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: words (month, day); sets bit 1 when today's month > month, or the months are equal and today's day > day.

## State touched

- Calls: [SettlementCond_ReadDateArgs](SettlementCond_ReadDateArgs.md)

## Notes

Name is ours (was sub_14034433C).

## Open questions

None recorded.
