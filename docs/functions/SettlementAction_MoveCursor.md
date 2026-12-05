# SettlementAction_MoveCursor

- **Address:** `0x140344688`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_MoveCursor(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** sub_14015D7AC, sub_1402489C4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 36: the action 'move the map cursor to a town'.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: dword_140D493CC[0] = word 0 (255 = the current town dword_140D493E8); dword_140D496C4 = town + 1; it sets 0x200 when the map can move there (sub_14015D7AC on the map agent, or sub_1402489C4 off the map); bit 0 is always set.

## Notes

The 0x200 bit is built in the result word by an or with a register, not as an immediate compare.

## Open questions

None recorded.
