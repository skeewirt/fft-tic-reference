# WorldMapPlacesAreKeptInFixedArrays

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [WorldMap_InitLocations](../functions/WorldMap_InitLocations.md), [WorldMapScreen_BindNodes](../functions/WorldMapScreen_BindNodes.md), [WorldMapNode_SetLocationState](../functions/WorldMapNode_SetLocationState.md), [WorldMapAgent_CreateAddons](../functions/WorldMapAgent_CreateAddons.md), [Town_IsMarked](../functions/Town_IsMarked.md), [Town_SetMarked](../functions/Town_SetMarked.md), [WorldMap_RefreshLocation](../functions/WorldMap_RefreshLocation.md), [TownMenu_BuildItems](../functions/TownMenu_BuildItems.md), [WorldEncounter_Roll](../functions/WorldEncounter_Roll.md), [Shop_BuildItemList](../functions/Shop_BuildItemList.md), [sub_14036E5DC](../functions/sub_14036E5DC.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The world map has 48 places (0 to 47, 47 meaning none). What it keeps for each lies in arrays of fixed length: 43 markers of the old map in static memory, two lists of 48 inside the map screen's object, and event variables for whether a place is shown and visited.

## Behavior

- V: the old map's markers are 43 records of 52 bytes at 0x140D4AFD0 (count dword 0x140D4B960; g_WorldRoadAnimFlags begins 4 bytes after the last): position at +8, state at +16 (bit 0x10 hidden), place on the screen at +40. Twelve instructions name them by a rip-relative address and seven by the image's base plus their offset. Their positions come from 48 records of 8 bytes at 0x1406933A0.
- V: the map screen (UIAddonFFTOWorldMapMain) holds 48 entries of 24 bytes at +520 (the place's node, its part, the Town row's locations_list and base) and 48 of 16 bytes at +2504 (state record: byte +8 shown). WorldMapAgent_CreateAddons makes two such screens, of 3504 and 3952 bytes.
- V: a place's node is found by name in the layout: Base<node_name> or Point<node_name> of the Town row; a row with an empty name has none.
- V: Town_IsMarked: places 0 to 42 are shown while event variable 512 + n is not 0; 44, 45 and 46 follow three flags of the story state; 43 and 47 are never shown.
- V: event variable 615 + n is asked together with it for places 0 to 15 (Town_CountsForNotices) and on arrival (WorldMap_ListArrivalChoices).
- V: the number after a place's variables is something else's: 556 (= 512 + 44) on are the roads, so a place past 42 has no variable of its own.
- V: the menu of a place is four bytes from 0x140693530 (byte +2 the old map's picture block, byte +3 = 1 for a town's menu), 44 rows; four instructions read it (WorldMap_InitLocations, WorldMap_TravelOrStartEvent, Tavern_HasNewEntries, TownMenu_BuildItems).
- V: the Locations list counts a place's errands in arrays of 48 on its stack (sub_14036E5DC), and an item's shops are 16 bits: bit 0x8000 >> n for towns 0 to 14; the last bit is set for 253 of the 256 items and no town reads it.
- V: random battles belong to places 24 to 42: three rows of 24 bytes a place at 0x1407B69D0, picked by the road the party came along (byte +0).

## Open questions

None recorded.
