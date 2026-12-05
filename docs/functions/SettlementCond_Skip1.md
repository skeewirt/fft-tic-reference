# SettlementCond_Skip1

- **Address:** `0x14034403C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_Skip1(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 12, 13, 20, 21)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcodes 12, 13, 20 and 21: steps over one argument word and tests nothing.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: the whole body is word_140D493B8 += 1.

## Notes

Name is ours (was sub_14034403C).

## Open questions

None recorded.
