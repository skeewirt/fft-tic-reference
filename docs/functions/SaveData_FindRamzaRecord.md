# SaveData_FindRamzaRecord

- **Address:** `0x140344794`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `unsigned int SaveData_FindRamzaRecord(void)`
- **Callers:** SettlementCond_RamzaBraveAtLeast, SettlementCond_RamzaBraveAtMost, SettlementCond_RamzaFaithAtLeast, SettlementCond_RamzaFaithAtMost
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the index of Ramza's save record: the first used record whose character byte is 1, 2 or 3.

## Behavior

- V: walks the first 50 of the 54 records of g_UnitSaveData (600 bytes each) and returns the first index whose byte +1 is not 0xFF and whose byte +0 is 1, 2 or 3; returns 50 when none matches.
- V: its callers read the record only for an index below 54 and fall back to a fixed low address otherwise, so the 'none' case reads record 50 (the 51st record).

## Referenced by

- Called by: [SettlementCond_RamzaBraveAtLeast](SettlementCond_RamzaBraveAtLeast.md), [SettlementCond_RamzaBraveAtMost](SettlementCond_RamzaBraveAtMost.md), [SettlementCond_RamzaFaithAtLeast](SettlementCond_RamzaFaithAtLeast.md), [SettlementCond_RamzaFaithAtMost](SettlementCond_RamzaFaithAtMost.md)
- Observed behaviours: [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md)

## Notes

Name is ours (was sub_140344794). I: characters 1, 2 and 3 are Ramza's chapter forms.

## Open questions

None recorded.
