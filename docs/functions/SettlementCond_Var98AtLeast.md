# SettlementCond_Var98AtLeast

- **Address:** `0x14034437C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_Var98AtLeast(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 18)
- **Callees:** EventVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 18: fails unless event variable 98 is at least a value.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: one word; sets bit 1 when EventVar_Read(98) < word.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md)

## Notes

Name is ours (was sub_14034437C).

## Open questions

None recorded.
