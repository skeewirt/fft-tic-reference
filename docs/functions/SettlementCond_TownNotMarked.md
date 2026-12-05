# SettlementCond_TownNotMarked

- **Address:** `0x140344910`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_TownNotMarked(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** Town_IsMarked

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 42: the entry fails when a town is marked.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: Town_IsMarked(word 0) true -> the test fails.

## State touched

- Calls: [Town_IsMarked](Town_IsMarked.md)

## Open questions

None recorded.
