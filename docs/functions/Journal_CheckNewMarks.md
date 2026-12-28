# Journal_CheckNewMarks

- **Address:** `0x140169B98`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char Journal_CheckNewMarks(void)`
- **Callers:** MenuEntry_UpdateCompleteMark
- **Callees:** Journal_MarksMatchRows, Journal_InitMarks, UserSituation_IsMet, NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether a Journal entry that is met has not been seen.

## Behavior

- V: first Journal_InitMarks when the first key word at g_GameUIManager+6666 is 0 or Journal_MarksMatchRows says no.
- V: walks the rows of table 122 by index. Byte g_GameUIManager+6922+i is 'met' (set from UserSituation_IsMet(row +0x0C); not asked again once set, nor for a seen row), byte +7050+i is 'seen'.
- V: returns 1 when a met row has its seen byte 0.

## State touched

- Calls: [Journal_MarksMatchRows](Journal_MarksMatchRows.md), [Journal_InitMarks](Journal_InitMarks.md), [UserSituation_IsMet](UserSituation_IsMet.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Was sub_140169B98.

## Open questions

None recorded.
