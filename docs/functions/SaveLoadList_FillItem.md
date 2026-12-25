# SaveLoadList_FillItem

- **Address:** `0x1401864A4`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `void SaveLoadList_FillItem(char **item, int *entry, int64_t ctx)`
- **Callers:** UIAddonFFTOSaveLoad_vfunc_7
- **Callees:** GUITextNode_SetTextById, GUITextNode_SetTextFormat, GUINode_FindDescendant, CharaRender_RegisterSlot, UITable_GetRowByKey, NxdTable_GetRowById (and others)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills one save/load list item from an entry: slot number, level, location, next event, date, play time, clear / auto marks, and registers the four preview sprites.

## Behavior

- V: level via `TextBoardNameLv` / `TextLv`, location via the UITable 0x34 row (`text_map`), next event `text_todo`, date from the timestamp (localtime), play time, clear / auto marks.
- V: `CharaRender_RegisterSlot` at 0x140187625, once per sprite record.
- V: nothing in it reads summary bytes +257..+274 (hero name, job).
- V: reads the DifficultyLevel row (nxd 111) whose key is the entry's play mode (entry dword +16) and shows its +0x18 (column ui_text, a key of the UI text table) as the play mode's name; no other DifficultyLevel column is read here (the four damage percentages belong to Battle_ScaleByDifficulty).
- V: the chapter line (node 'text_todo', part 'text') walks the Chapter rows (table 206) by index 0..6 (NxdTable_GetEntryByIndex), stops at the first row whose game_progress (+0x8) is greater than the entry's main-progress dword (entry +12) and shows the title (+0xC) of the last row passed; an empty string when the first row already stops. It is the only reader of the Chapter table (cache g_ChapterTable). The entry layout is the structure SaveListSlotEntry.
- V: a save item of kind 1 (item +24) shows the PlaceName of the ContinuousSortieConfirm row of the EventId (item +28) row's key (dword +0x14), column place_name_2 (+0x34), found through the table 230 lookup near 0x1401864A4.
- V: the Map row (table 60) comes from MapRow_GetById (0x1400F85F4, called at 0x140186AA8 and 0x140186E89): row +0x0C (place_name_2) at 0x140186AB2 is the place-name key, or row +8 (place_name) at 0x140186AB9 when +0x0C is 0; row +0x10 (place_name_3) at 0x140186EAA is the state or place key (also read at 0x140186EBD).
- V: an item of kind 1 is a save of situation 1 (between two battles): its place comes from the next event's EventId link key, and the link's kind is not looked at.

## State touched

- Calls: [GUITextNode_SetTextById](GUITextNode_SetTextById.md), [GUITextNode_SetTextFormat](GUITextNode_SetTextFormat.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [CharaRender_RegisterSlot](CharaRender_RegisterSlot.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [NxdTable_GetRowById](NxdTable_GetRowById.md)
- Reads: [g_CharaRenderMgr](../globals/g_CharaRenderMgr.md), [g_UINameTable](../globals/g_UINameTable.md), [g_ChapterTable](../globals/g_ChapterTable.md), [SaveListSlotEntry](../structs/SaveListSlotEntry.md)

## Referenced by

- Observed behaviours: [MapRowPlaceNameKeys](../behaviors/MapRowPlaceNameKeys.md), [PlaceTextOfAMapIdComesFromTheMapRowAndTheTownRow](../behaviors/PlaceTextOfAMapIdComesFromTheMapRowAndTheTownRow.md), [PlayModeDamagePercent](../behaviors/PlayModeDamagePercent.md), [SaveCardJobIsTheLeadersPartyJobWordLowByte](../behaviors/SaveCardJobIsTheLeadersPartyJobWordLowByte.md), [SaveSlotChapterLine](../behaviors/SaveSlotChapterLine.md)
- Reads tables: [NxdDataChapter](../tables/NxdDataChapter.md), [NxdDataContinuousSortieConfirm](../tables/NxdDataContinuousSortieConfirm.md), [NxdDataEventId](../tables/NxdDataEventId.md)

## Notes

Each address was re-checked against the decompile.

## Open questions

None recorded.
