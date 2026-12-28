# Lore_CheckNewMarks

- **Address:** `0x1401705E0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char Lore_CheckNewMarks(__int64 screen)`
- **Callers:** MenuEntry_UpdateCompleteMark
- **Callees:** LoreDictionary_BuildList, LoreDictionary_IndexOfKey, LoreDictionary_CurrentRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Marks the lore entries whose text changed since they were read and answers whether any is marked.

## Behavior

- V: walks LoreDictionary_BuildList(screen, 4, ..); entries with an index below 150.
- V: two bytes an entry at g_GameUIManager+7178 and a word, the row last seen, at +7478. When the first byte is 0, the word is not 0xFFFF and LoreDictionary_CurrentRow gives another row, both bytes become 1.
- V: returns 1 when any entry has its second byte set.

## State touched

- Calls: [LoreDictionary_BuildList](LoreDictionary_BuildList.md), [LoreDictionary_IndexOfKey](LoreDictionary_IndexOfKey.md), [LoreDictionary_CurrentRow](LoreDictionary_CurrentRow.md)

## Notes

Was sub_1401705E0.

## Open questions

None recorded.
