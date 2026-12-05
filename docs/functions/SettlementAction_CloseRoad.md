# SettlementAction_CloseRoad

- **Address:** `0x140344600`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_CloseRoad(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 33: the action 'close a road between two towns'.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: result bits 0x101; dword_140D493CC[0] = word 0 (town), dword_140D493D0 = word 1 (town_2); the caller runs WorldMap_StartRoadAnimation (close).

## Open questions

None recorded.
