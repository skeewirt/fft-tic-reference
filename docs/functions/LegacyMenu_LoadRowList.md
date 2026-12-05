# LegacyMenu_LoadRowList

- **Address:** `0x1402B29D8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *LegacyMenu_LoadRowList(void)`
- **Callers:** the legacy menu tasks
- **Callees:** BattleCommand_BuildScreen

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the row id list of the legacy menu named by the screen block into the live row array and starts the menu command screen.

## Behavior

- V: the menu id is the signed word at +872 of the active screen block; the row count comes from LegacyMenuRowCounts and the list from LegacyMenuRowListPointers.
- V: each row byte is turned into a text id by subtracting a fixed base and stored in the live row array; at most 7 rows are shown on a page (the first word is the count shown, the second the overflow).
- V: ends by calling the command screen builder BattleCommand_BuildScreen.
- V: each list byte is read signed and stored as the u16 row id (byte - 0x6FD5) truncated to 16 bits; the visible count is min(count, 7) and the scroll range count - 7 when the count is 7 or more; there is no list terminator, the end is the count byte (LegacyMenuRowLists).
- V (seen live 2026-12-04): it never ran in a traced play of the title, world map, roster, Status and a random battle.

## State touched

- Calls: [BattleCommand_BuildScreen](BattleCommand_BuildScreen.md)

## Referenced by

- Observed behaviours: [ClassicDrawingPathIsNotShownInEnhanced](../behaviors/ClassicDrawingPathIsNotShownInEnhanced.md), [LegacyMenuRowLists](../behaviors/LegacyMenuRowLists.md)
- Reads tables: [LegacyMenuRowCounts](../tables/LegacyMenuRowCounts.md), [LegacyMenuRowListPointers](../tables/LegacyMenuRowListPointers.md)

## Notes

Name is ours; the existing name of the callee comes from an earlier pass.

## Open questions

None recorded.
