# SettlementCond_Skip3

- **Address:** `0x140344050`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_Skip3(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 23)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 23: steps over three argument words and tests nothing.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: the whole body is word_140D493B8 += 3.

## Notes

Name is ours (was sub_140344050).

## Open questions

None recorded.
