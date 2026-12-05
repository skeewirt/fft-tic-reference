# ChronicleCharaList_GetEntry

- **Address:** `0x1401E6164`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `UIChronicleCharaListRow *ChronicleCharaList_GetEntry(int key1, int key2)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the UIChronicleCharaList row of a (set key, entry key) pair.

## Behavior

- V: reached through the table cache qword_143CDA6D8; the other function of that cache, ChronicleCharaList_BuildForPeriod, only sets entry keys.
- V: the out value is NxdTable_GetEntryByKeys2 of the table for the two keys, or 0 when the table is not loaded; every LoreDictionary_*ByPair function, GlossaryCharacterPage_Fill, ChronicleCharaList_FillCell and ChronicleCharaList_IndexOfPair get their row through it.

## State touched

- Reads: [g_UIChronicleCharaListTable](../globals/g_UIChronicleCharaListTable.md)

## Open questions

None recorded.
