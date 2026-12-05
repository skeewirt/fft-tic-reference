# SettlementAction_OpenBaseAlt

- **Address:** `0x140344664`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_OpenBaseAlt(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 35: as opcode 34 with another result bit.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: result bits 0x801; dword_140D493CC[0] = word 0; it does not advance the read index; WorldMap_OpenBaseForTown takes its second argument from which of the two bits is set.

## Open questions

None recorded.
