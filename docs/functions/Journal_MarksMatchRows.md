# Journal_MarksMatchRows

- **Address:** `0x14016A308`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char Journal_MarksMatchRows(void)`
- **Callers:** Journal_CheckNewMarks
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether the stored Journal keys are still those of the table.

## Behavior

- V: compares the 128 words at g_GameUIManager+6666 with the key of each row of table 122 by index (0 past the last row); 1 when all match.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [Journal_CheckNewMarks](Journal_CheckNewMarks.md)

## Notes

Was sub_14016A308.

## Open questions

None recorded.
