# SettlementAction_Op31

- **Address:** `0x140344584`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_Op31(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 31: the action 'write an event variable'.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: result bits 0x41; dword_140D493CC[0] = word 0, dword_140D493D0 = word 1.
- V: the callers that act on mask 64 call EventVar_Write(CC[0], D0).

## Referenced by

- Observed behaviours: [StockTown22Entry11WritesVariable0](../behaviors/StockTown22Entry11WritesVariable0.md)

## Open questions

None recorded.
