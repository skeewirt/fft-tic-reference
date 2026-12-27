# EquipAbilityList_Build

- **Address:** `0x140367D24`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void EquipAbilityList_Build(int64_t screen, unsigned int tab, char keep_selection)`
- **Callers:** sub_1403358FC
- **Callees:** sub_1400ED3E8, JobScreen_BuildTabList, sub_1400ED328, memset, EquipAbilityList_FillEntry, sub_140128FFC, sub_1400ED474, sub_1400ED42C, StatusScreen_RefreshList

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list a row of the Equip & Abilities panel opens (second command, reaction, support or movement abilities) for the selected party unit and hands each entry to the screen's list.

## Behavior

- V: the open row comes from sub_1400ED3E8 (the panel's cursor byte, 5..9); row 5 (the job command) builds nothing; row 6 (second command) uses list kind 4; rows 7..9 use kind 5 with tab 0, kind 6 with tab 1, kind 4 with any other tab.
- V: JobScreen_BuildTabList(row - 5, kind) fills g_JobAbilityPairList and returns the entry count; without keep_selection (or with tab 1) sub_1400ED328 sets the tab state.
- V: each entry (4 words: job, ability or skillset word with its list flags) is turned into a list row by EquipAbilityList_FillEntry and added to the screen's list (sub_140128FFC) when the screen is open.
- V: the entry filler's flag argument is 1 only for row 6 (the second command list) of a unit whose +62 word is 0 (row 5 never gets this far).
- V: with keep_selection the selection is clamped to the new count (sub_1400ED474, sub_1400ED42C); otherwise the list is refreshed by StatusScreen_RefreshList.

## State touched

- Calls: [sub_1400ED3E8](sub_1400ED3E8.md), [JobScreen_BuildTabList](JobScreen_BuildTabList.md), [sub_1400ED328](sub_1400ED328.md), [EquipAbilityList_FillEntry](EquipAbilityList_FillEntry.md), [StatusScreen_RefreshList](StatusScreen_RefreshList.md)

## Referenced by

- Observed behaviours: [EquipCardRowIsTheSlotIndex](../behaviors/EquipCardRowIsTheSlotIndex.md)

## Notes

Whole function read (474 bytes). The +62 word of the menu record is 1 for a unit whose command set is a monster's (176 to 223; PartyUnit_FillFromWork).

## Open questions

None.
