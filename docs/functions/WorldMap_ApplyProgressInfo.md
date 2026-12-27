# WorldMap_ApplyProgressInfo

- **Address:** `0x140341094`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_ApplyProgressInfo(void)`
- **Callers:** WorldMap_InitLocations, sub_1402B340C, sub_1402D50E4
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByKeys2, NxdEntry_GetRow, UserSituation_IsMet

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the world-map progress rows that the story counters select to the world-map location values.

## Behavior

- V: skipped while the low dword of g_EventSkipFlags is set.
- V: for each GameProgress (nxd 92) counter index i: counter = g_UserSituation +24 + 4i; row = GameProgress (i, counter); then the WorldMapProgressInfo (nxd 123) row named by the GameProgress columns world_map_progress_info (+0x08) and world_map_progress_info_2 (+0x0C).
- V: when that row's +0x1C (column user_situation) is 0 or UserSituation_IsMet holds, its +8 (column town) and +0xC (column town_2; 47 = none) give the story marks: mark 3 = town and mark 2 = town_2 of counter 0's row, mark 1 = town of the other counters' rows (the last one met). A value 47 leaves the mark at its start value -1.
- V: the marks are stored in three bytes (g_WorldStoryMarks): 0x1411A73F6 = column town of counter 0's row, 0x1411A73F5 = its town_2, 0x1411A73F4 = town of the other counters' rows; sub_14033FB84 resets them to -1. The map screen (+2472, four dwords) is handed only the marks that changed (-1 = unchanged).
- V: the Locations list (sub_14036E5DC) takes its own two story places from the columns town and town_2 of counter 0's row without testing that row's user_situation.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [UserSituation_IsMet](UserSituation_IsMet.md)

## Referenced by

- Called by: [Tavern_Leave](Tavern_Leave.md)

## Open questions

? what the map screen does with the marks (I: the values are kept at world-map screen +3308 / +3312 by WorldMapScreen_SetProgress and compared with location ids by sub_14036E5DC, which marks the location records with state 3 / 2).
