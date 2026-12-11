# JobScreen_ShowJobAbilities

- **Address:** `0x1402BA1FC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void JobScreen_ShowJobAbilities(int16 job, uint8 flag)`
- **Callers:** JobScreen_UpdateState
- **Callees:** JobRecord_FromJobId, JobScreen_BuildJobTabRows, sub_14028A770, EquipAbilityList_FillEntry, sub_140116140

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the job screen's detail panel for a job: the skillset header row and the four ability tabs of the current party unit.

## Behavior

- V: the unit is g_PartyUnits[word_141811428]; when it is not in a special state (+62 <= 0) and the job is its own, the header shows its secondary skillset (+94), otherwise the job's JobTable row skillset (row guard: job < 0x40 + 0x6E, built in a register).
- V: adds the header record (JobCommand row of the skillset, JobRecord_FromJobId) to the UI list, then for tabs 0..3 the rows of JobScreen_BuildJobTabRows (or sub_14028A770 for the own job) through EquipAbilityList_FillEntry.
- V: called from JobScreen_UpdateState with the job of the selected tree / list entry (or -1).
- V: the rows come from a stack list of 146 rows of 8 bytes (at rsp + 0x1F0, a frame offset; word 0 = 0 and word 1 = all ones per row before each build); for each tab the builder's count rows go to the page list one by one through EquipAbilityList_FillEntry and JobPageList_AddRow, whose row array grows, so the 146 rows are the only bound.
- V: the stack list's address is formed by four instructions (the clear loop 0x1402BA3AF, the two builder calls' arguments 0x1402BA3D5 / 0x1402BA401 and the row loop 0x1402BA4AC, each a lea of rbp + 0xF0).
- V: the view it builds is tab 0 (the job command row, when the unit is not a special unit), then tabs 1..4 through JobChangeAddon_OpenAbilityTab (a header pair per tab with rows, a blank to even the line) and their ability rows; JobChangeAddon_StepAbilityView moves the cursor over it.

## State touched

- Calls: [JobRecord_FromJobId](JobRecord_FromJobId.md), [JobScreen_BuildJobTabRows](JobScreen_BuildJobTabRows.md), [EquipAbilityList_FillEntry](EquipAbilityList_FillEntry.md)

## Referenced by

- Observed behaviours: [UIEquipAbilitySlotFeedsIconAndSubTabs](../behaviors/UIEquipAbilitySlotFeedsIconAndSubTabs.md)
- Reads tables: [JobTable](../tables/JobTable.md)

## Notes

The row bound 0xAE is built in a register as 0x40 + 0x6E by a 3-byte instruction; a job id at or above it gets no header skillset (0), and the tab rows then fault in Job_BuildTabAbilityList.

## Open questions

None recorded.
