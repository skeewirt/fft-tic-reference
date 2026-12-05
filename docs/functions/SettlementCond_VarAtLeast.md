# SettlementCond_VarAtLeast

- **Address:** `0x1403440AC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_VarAtLeast(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 2)
- **Callees:** EventVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 2: fails unless an event variable is at least a value.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: words (variable, value); sets bit 1 when EventVar_Read(variable) < value (signed compare).

## State touched

- Calls: [EventVar_Read](EventVar_Read.md)

## Notes

Name is ours (was sub_1403440AC).

## Open questions

None recorded.
