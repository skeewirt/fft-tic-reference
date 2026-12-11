# EquipAbilityList_FillEntry

- **Address:** `0x140367AA0`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `char EquipAbilityList_FillEntry(uint8_t *row, const int16_t *entry, int index, char flag)`
- **Callers:** JobScreen_OpenJobPage, JobScreen_ShowJobAbilities, sub_1403369F8, EquipAbilityList_Build
- **Callees:** memset, AbilityRow_FillFromKey, JobRecord_FromJobId, JobScreen_BuildJobTabRows, Job_IdToIndex, Ability_GetJpCost, sub_1400ED3E8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one 180-byte list row from a 4-word ability list entry: the ability's name and icon, its job, its JP cost, and the equipped / blocked / not-learnable marks.

## Behavior

- V: the row is cleared, then AbilityRow_FillFromKey(row, entry word 1 & 0x3FF) fills the ability's text (2026-11-10 reading: through AbilityTable_GetRow, which reads NXD table 39 with NxdTable_GetRowById); row +172 = index.
- V: JobRecord_FromJobId(row + 80, entry word 0 with the selected unit's +112 byte and job +36) fills the job part.
- V: with flag set: row +179 = 1 unless JobScreen_BuildJobTabRows(unit, job, 15, 0, 8) finds a row in one of three tries (then 0).
- V: without flag: when the entry word has no bit 0x1000 (not learned), row +156 = Ability_GetJpCost(id) and +160 = the unit's JP in that job (record +202 + 2 * job index); row +177 = (word & 0x800) != 0 and +178 = (word & 0x2000) != 0.
- V: last, when the panel row (sub_1400ED3E8) is 5..9: row +176 = 1 when row +64 equals the selected unit's word at +84 + 2 * panel row (+94 .. +102), the entry the slot holds.

## State touched

- Calls: [AbilityRow_FillFromKey](AbilityRow_FillFromKey.md), [JobRecord_FromJobId](JobRecord_FromJobId.md), [JobScreen_BuildJobTabRows](JobScreen_BuildJobTabRows.md), [Job_IdToIndex](Job_IdToIndex.md), [Ability_GetJpCost](Ability_GetJpCost.md), [sub_1400ED3E8](sub_1400ED3E8.md)
- Reads: [g_PartyUnits](../globals/g_PartyUnits.md)

## Referenced by

- Called by: [EquipAbilityList_Build](EquipAbilityList_Build.md), [EquipAbilityList_RefreshMarks](EquipAbilityList_RefreshMarks.md), [JobScreen_OpenJobPage](JobScreen_OpenJobPage.md), [JobScreen_ShowJobAbilities](JobScreen_ShowJobAbilities.md)
- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md), [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md)

## Notes

Was sub_140367AA0 (hand-written sheet replaced: it read the row as a page of the job screen). Whole function read (642 bytes). The equipped mark compares with the one word of the open slot, so only one entry of a list is marked equipped.

## Open questions

? the meaning of the 0x2000 mark (row +178).
