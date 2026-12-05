# SettlementAction_StoreVarPairs

- **Address:** `0x140344438`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_StoreVarPairs(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 26: stores four (value, argument) pairs as action arguments.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: four pairs: dword_140D493BC[i] = word 2i, dword_140D493CC[i] = word (2i + 1); result bits 5, plus 8 when word 1 is 359 or 362.
- I: the 8 flag marks two special event numbers; what the action does with the pairs is not followed.

## Open questions

? what the action of opcode 26 does with its four pairs.
