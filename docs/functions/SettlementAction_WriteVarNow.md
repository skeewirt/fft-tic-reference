# SettlementAction_WriteVarNow

- **Address:** `0x1403444DC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_WriteVarNow(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 28)
- **Callees:** EventVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 28: writes an event variable at once and lets the walk go on.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: words (variable, value); calls EventVar_Write(variable, value) and sets no result bit, so the entry's next words still run.

## State touched

- Calls: [EventVar_Write](EventVar_Write.md)

## Notes

Name is ours (was sub_1403444DC).

## Open questions

None recorded.
