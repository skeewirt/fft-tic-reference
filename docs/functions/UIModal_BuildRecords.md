# UIModal_BuildRecords

- **Address:** `0x1400FDD98`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIModal_BuildRecords(UIModalList *list)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow, sub_1400FEDF8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of modal records from the UIModal table (333), one 28-byte record per row.

## Behavior

- V: walks all rows by index; each record gets: up to the row's array count dwords copied from the array at row + (dword +0x0C) (the count is the dword at +0x10), the row's running index, the row dword +8 (read at 0x1400FDEB2) and the row byte +0x14 (0x1400FDED9).
- V: sorts the records (sub_1400FEDF8), clears a parallel dword array and sets the built flag byte (+1048).
- V: the record layout is UIModalRecord.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours. The records are read by UIAddon_OnEventBase (the add-on id array, element +0x00..+0x0F: the UIModal column ui_addons) and by UIModal_FindActiveRow (element +0x10, the row number). UIModal +8 (priority) is the sort key (sub_1400FEDF8, highest first) and +0x14 (record +0x18) is read by UIModal_FindActiveRow for the name binding. Earlier text: no reader of record +0x14 or +0x18 was found.

## Open questions

None recorded.
