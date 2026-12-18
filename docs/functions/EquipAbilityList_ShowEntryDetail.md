# EquipAbilityList_ShowEntryDetail

- **Address:** `0x14033564C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void EquipAbilityList_ShowEntryDetail(uint8_t *addon, int32_t entry)`
- **Callers:** sub_1403358FC
- **Callees:** sub_1400ED3E8, CommandCard_Init, StatusPreview_Build, JobCommandList_SetRecord, sub_1400ED394, JobRecord_FromJobId, AbilityCard_FillRow, sub_1402A286C, sub_1402A102C, UIListGadget_SetCount, sub_140336444

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the ability card of the ability list's entry under the list cursor.

## Behavior

- V: only for the card rows 5..9 (row 7 and later, or with a second command set); builds the card of the pair entry (word_142E93E42[4 * entry] & 0x3FF, job from g_JobAbilityPairList) into the list window's command card.
- V: the entry's id word is read at 0x1403356AC as soon as the row is known to be 5..9, before any test of the list's count; the count (sub_1400ED394) is tested only later, on the card branch: with a count of 0 no card is built, and sub_140336444 is called either way.
- V: rows 5 and 6 of a unit with no second command set take the other branch: CommandCard_Init, StatusPreview_Build(id, row), and the result goes to the job command window with JobCommandList_SetRecord.
- V: the entry is the list's cursor: its one call site (0x14033624F in sub_1403358FC) passes sub_1400ED474's answer right after EquipAbilityList_Build has built the list, or the entry the card's cursor step reported. Nothing on the way tests it for a negative value.
- V (seen live 2026-12-17): opening the Reaction list of a unit that has learned no reaction ability (the list says 'No abilities learned.') calls it with entry -1 and row 7. The read at 0x1403356AC is then the word 6 bytes before g_JobAbilityPairList (entry -1 of an 8-byte row, word +2: inside qword_142E93E38, the global in front of the list), masked to 10 bits; the list's count is 0, so no card is built from it.
- I: the Support and Movement lists (rows 8 and 9) of a unit with nothing learned in them do the same; from the shared code path, and the empty Movement list was opened live without a card.
- V: sub_140336444, called last on the card branch, copies the unit's five ability words (+94..+102), puts the id of the list entry under the cursor (its own read through sub_1400ED474, the same word and mask) in the place of the card's row, and rebuilds the equipment preview from the copy (sub_140287118); the unit's record is not written.
- I: with an empty list that id is the same word in front of the list, so the preview is built with whatever it holds as the slot's ability; from the code, the cursor value inside sub_140336444 was not read live.

## State touched

- Calls: [sub_1400ED3E8](sub_1400ED3E8.md), [CommandCard_Init](CommandCard_Init.md), [StatusPreview_Build](StatusPreview_Build.md), [JobCommandList_SetRecord](JobCommandList_SetRecord.md), [JobRecord_FromJobId](JobRecord_FromJobId.md), [AbilityCard_FillRow](AbilityCard_FillRow.md), [UIListGadget_SetCount](UIListGadget_SetCount.md), [sub_140336444](sub_140336444.md)

## Notes

Read whole 2026-12-17 (first read 2026-12-11).

## Open questions

None recorded.
