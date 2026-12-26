# BattleMenus_ListUnits

- **Address:** `0x140360780`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int64_t BattleMenus_ListUnits(int16_t sortMode)`
- **Callers:** UnitWork_BuildForSlot (0x140285247, list modes 101 and 104)
- **Callees:** PartyUnit_FillFromWorkRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lists the units of the running battle for the menus: one 640-byte menu record for each unit present, then the order in which the Units screen shows them.

## Behavior

- V: walks the 21 records of g_BattleUnitTable; when the byte at 0x140C6AD8B is set it takes the two units named at 0x140D40480 instead.
- V: a unit that is a crystal (+0x61 bit 0x40) or a chest (+0x62 bit 0x01) gets no record.
- V: each listed unit's record is made by PartyUnit_FillFromWorkRecord at 0x143C46770 + 640 x place; its place goes into the order words at 0x143C46740, the number listed into the word 0x143C4676C.
- V: the order words are then put in order with a bubble sort: the bytes at 0x1407B26F0 name the keys, first to last, and the byte at 0x14071F060 + key says which word of the menu record a key compares (signed). Key 1 and the keys from 4 on put the larger value first. The next key is looked at only when two units are equal.
- V: a pointer to each record is then written in that order from 0x141D3A630 on.
- V: returns the number of units listed.

## State touched

- Calls: [PartyUnit_FillFromWorkRecord](PartyUnit_FillFromWorkRecord.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

## Referenced by

- Observed behaviours: [EmptyUnitRecordsKeepTheirNumber](../behaviors/EmptyUnitRecordsKeepTheirNumber.md)

## Notes

Source: exe code read 2026-12-26. UnitWork_BuildForSlot copies the list into the party's (g_PartyUnits).

## Open questions

? which screen sets the byte at 0x140C6AD8B.
