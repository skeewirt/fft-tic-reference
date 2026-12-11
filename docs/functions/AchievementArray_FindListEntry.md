# AchievementArray_FindListEntry

- **Address:** `0x1400DC5B0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool AchievementArray_FindListEntry(int rowKey, uint16_t listKey, int value, int *outIndex)`
- **Callers:** ten call sites: 0x1400DCD3C, 0x1400DD748, 0x1400DD7AC, 0x1400DD94C, 0x1400DDA00, 0x1400DDA64, 0x1400DDB68, 0x1400DDBCC, 0x1400DDD64, 0x1400DDDC8
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Searches one AchievementArray row for a (list key, value) pair and returns the index of the matching element.

## Behavior

- V: fetches the AchievementArray table (213, cache global at 0x143CDA0A0) and the row whose key is rowKey (0x1400DC5E7, 0x1400DC601).
- V: the loop count is the row dword +0x10 (0x1400DC63F); the element base is the row plus the row dword +0x0C (0x1400DC65B); elements are 8 bytes.
- V: element +0 (a 16-bit value) is compared with listKey (0x1400DC667) and element +4 (a dword) with value (0x1400DC66E); on a match the element index is written to *outIndex (0x1400DC681) and the function returns 1, otherwise 0.
- V: ten call sites pass a row key, a list key and a value; the returned index addresses a mark byte array of the achievement manager (behaviour AchievementArrayChecksMarkLists).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md)
- Reads: [g_AchievementArrayTable](../globals/g_AchievementArrayTable.md)

## Referenced by

- Observed behaviours: [AchievementArrayChecksMarkLists](../behaviors/AchievementArrayChecksMarkLists.md)

## Notes

Reads AchievementArray row +0x0C / +0x10 only; the row's +0x00, +0x04 and +0x14 columns are never read.

## Open questions

? what the list keys 81 and 83 and the value space of the second element (10..245) stand for.
