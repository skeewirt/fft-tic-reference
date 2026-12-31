# Tavern_HasNewEntries

- **Address:** `0x140344B68`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int Tavern_HasNewEntries(int town)`
- **Callers:** WorldMap_ScreenInput, Tavern_Leave, sub_140345FE4
- **Callees:** TavernRumour_IsAvailable, Errand_IsOffered, Errand_IsAnnounced, Errand_GetTownState, Town_CountsForNotices, Item_GetRecord, WorldMapLocation_FillIconAndNames, WorldMenu_AllocOverlayRecord, WorldMenu_AllocWindowRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens a town's menu (Outfitter, Tavern, Warriors' Guild, Poachers' Den), with the marks for what is new in each. (Its name tells only the marks.)

## Behavior

- V: readies the menu's picture and window records of the old menu (kind 4 in 0x140D4C948), raises the menu depth 0x140D8DBA0 by one and answers the depth from before.
- V: with the Enhanced interface the four marks go to the town menu of the map's agent (+472 on it), with the town's name and picture (WorldMapLocation_FillIconAndNames) and its errand mark (Errand_GetTownState).
- V: the marks: new goods (g_ItemNewFlags), new rumours or errands (g_RumourNewFlags, g_ErrandNewFlags), new carcasses (g_PoachNewFlags). First the whole world is looked through, towns 0..14 for goods and 0..42 for the others (Town_CountsForNotices); a kind with nothing new anywhere has its byte of 0x1411A7280 cleared. Then this town alone.
- V (seen live 2026-12-31): it opens a town's menu wherever the party stands on the map, on a battlefield's place too.

## State touched

- Calls: [TavernRumour_IsAvailable](TavernRumour_IsAvailable.md), [Errand_IsOffered](Errand_IsOffered.md), [Errand_IsAnnounced](Errand_IsAnnounced.md), [Errand_GetTownState](Errand_GetTownState.md), [Town_CountsForNotices](Town_CountsForNotices.md), [Item_GetRecord](Item_GetRecord.md), [WorldMapLocation_FillIconAndNames](WorldMapLocation_FillIconAndNames.md), [WorldMenu_AllocOverlayRecord](WorldMenu_AllocOverlayRecord.md), [WorldMenu_AllocWindowRecord](WorldMenu_AllocWindowRecord.md)

## Referenced by

- Called by: [Tavern_Leave](Tavern_Leave.md), [WorldMap_ScreenInput](WorldMap_ScreenInput.md)
- Observed behaviours: [PoachersDenNewFlags](../behaviors/PoachersDenNewFlags.md), [RumourNewFlagsAreIndexedByTheLowByteOfTheId](../behaviors/RumourNewFlagsAreIndexedByTheLowByteOfTheId.md), [ScreenMusicComesFromBGMTransitionRows](../behaviors/ScreenMusicComesFromBGMTransitionRows.md), [TownNewsMessages](../behaviors/TownNewsMessages.md)

## Notes

The name is from an earlier reading of its rumour loops alone.

## Open questions

None recorded.
