# SettlementAction_ShowMessage

- **Address:** `0x14034450C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementAction_ShowMessage(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 29)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 29: the action 'show a world-menu message'.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: one word; result bits 0x11 and dword_140D493CC[0] = the word. The mask-16 caller (sub_14033F8C0, run from WorldMap_InitLocations) then shows message word + 22528 with WorldMenu_ShowPagedMessage.

## Notes

Name is ours (was sub_14034450C).

## Open questions

None recorded.
