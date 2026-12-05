# SettlementAction_Op30

- **Address:** `0x140344538`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_Op30(void)`
- **Callers:** the settlement condition evaluator (through tbl_EventSettlementConditionHandlers)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 30: the action 'start a battle from a town menu row' (three arguments).

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode). It reads its words from the list qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 holds the result: bit 0 = an action was reached, bit 1 = a test failed, higher bits = which action.
- V: result bits 0x21; dword_140D493CC[0], dword_140D493D0 and dword_140D493D4 = word 0, word 1, word 2.
- V: the only caller passing mask 32 is sub_1403456D4 (the old world menu's screen stack), after a town menu row other than 93..96 is picked (event variable 92 = row - 237): it sets the continuous-battle flag, takes the next event from tbl_WorldmapSettlementEventPicks row word 0 (10 words: event, the value for variable 53, then 8 entry keys of which one is drawn at random into variable 50), sets variable 52 = 1, variable 39 = word 1 and variable 104 = a random number below word 2.

## Open questions

? whether Enhanced runs the old world menu path that asks for this bit.
