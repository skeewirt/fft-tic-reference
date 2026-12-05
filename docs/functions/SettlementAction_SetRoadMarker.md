# SettlementAction_SetRoadMarker

- **Address:** `0x14034494C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_SetRoadMarker(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 43: fails while the map agent is busy; else an action with one argument.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: fails when the map agent's +3316 is above 0 or its state +228 is 5; else result bits 0x1001 and dword_140D493CC[0] = word 0.
- V: the caller that acts on 0x1000 stores CC[0] in the map agent's +3316 and evaluates again.

## Notes

The 0x1000 bit is in the combined 0x1001 result built by the handler; the callers test 0x1000.

## Open questions

? what the map agent's +3316 value selects.
