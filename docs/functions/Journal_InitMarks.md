# Journal_InitMarks

- **Address:** `0x14016A194`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 Journal_InitMarks(void)`
- **Callers:** Journal_CheckNewMarks
- **Callees:** memset, NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the Journal's marks over.

## Behavior

- V: zeroes 256 bytes at g_GameUIManager+6666 (128 words of row keys), fills the 128 bytes at +6922 and at +7050, then for each row of table 122 stores its key and zeroes its two bytes.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [Journal_CheckNewMarks](Journal_CheckNewMarks.md)

## Notes

Was sub_14016A194.

## Open questions

None recorded.
