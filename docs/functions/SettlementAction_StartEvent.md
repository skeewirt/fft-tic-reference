# SettlementAction_StartEvent

- **Address:** `0x1403443FC`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_StartEvent(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 25: the action 'start an event'.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: result bits 9; dword_140D493CC[0] = word 0 (the event number), dword_140D493D0 = word 1.

## Open questions

None recorded.
