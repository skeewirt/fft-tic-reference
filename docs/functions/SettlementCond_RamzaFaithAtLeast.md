# SettlementCond_RamzaFaithAtLeast

- **Address:** `0x140344824`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_RamzaFaithAtLeast(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 39)
- **Callees:** SaveData_FindRamzaRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 39: fails unless Ramza's saved Faith is at least a value.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: one word; reads byte +0x1F (start_faith) of Ramza's save record and sets bit 1 when it is below the word.

## State touched

- Calls: [SaveData_FindRamzaRecord](SaveData_FindRamzaRecord.md)

## Notes

Name is ours (was sub_140344824).

## Open questions

None recorded.
