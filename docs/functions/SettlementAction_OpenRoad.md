# SettlementAction_OpenRoad

- **Address:** `0x1403445C0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_OpenRoad(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 32: the action 'open a road between two towns'.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: result bits 0x81; dword_140D493CC[0] = word 0 (town), dword_140D493D0 = word 1 (town_2); the caller runs WorldMap_StartRoadAnimation (open).

## Open questions

None recorded.
