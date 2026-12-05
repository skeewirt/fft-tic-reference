# SettlementCond_RamzaBraveAtLeast

- **Address:** `0x14034473C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void SettlementCond_RamzaBraveAtLeast(void)`
- **Callers:** SettlementEvent_EvaluateConditions (through the handler table: opcode 37)
- **Callees:** SaveData_FindRamzaRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Settlement condition opcode 37: fails unless Ramza's saved Brave is at least a value.

## Behavior

- V: handler of the settlement condition table (tbl_EventSettlementConditionHandlers, 44 entries, index = the EnhancedWorldEvent condition opcode); it reads its words from qword_140D493B0 at index word_140D493B8 and advances the index; dword_140D493A0 bit 1 = a test failed.
- V: one word; reads byte +0x1E (start_brave) of the save record SaveData_FindRamzaRecord returns and sets bit 1 when it is below the word.

## State touched

- Calls: [SaveData_FindRamzaRecord](SaveData_FindRamzaRecord.md)

## Notes

Name is ours (was sub_14034473C).

## Open questions

None recorded.
