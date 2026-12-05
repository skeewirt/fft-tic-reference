# SettlementCond_GilAtLeast

- **Address:** `0x140344210`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_GilAtLeast(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 14)
- **Callees:** EventVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 14: fails unless the party has at least 10 x n gil.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: one word n; sets bit 1 when EventVar_Read(44) (the gil) < 10 x n.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md)

## Notes

Name is ours (was sub_140344210).

## Open questions

None recorded.
