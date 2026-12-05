# SettlementCond_RamzaFaithAtMost

- **Address:** `0x14034487C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_RamzaFaithAtMost(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 40)
- **Callees:** SaveData_FindRamzaRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 40: fails unless Ramza's saved Faith is at most a value.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: as opcode 39 with the test 'above the word'.

## State touched

- Calls: [SaveData_FindRamzaRecord](SaveData_FindRamzaRecord.md)

## Notes

Name is ours (was sub_14034487C).

## Open questions

None recorded.
