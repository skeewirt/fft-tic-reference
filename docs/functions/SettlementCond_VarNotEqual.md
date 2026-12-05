# SettlementCond_VarNotEqual

- **Address:** `0x140344068`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_VarNotEqual(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** EventVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 1: the entry fails unless an event variable has a value.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: EventVar_Read(word 0) != word 1 -> the test fails (bit 1).

## State touched

- Calls: [EventVar_Read](EventVar_Read.md)

## Open questions

None recorded.
