# Tavern_Leave

- **Address:** `0x1402D50E4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void Tavern_Leave(void)`
- **Callers:** Tavern_TopInput
- **Callees:** WorldMenu_RunTopCloseHook, TownMenu_BuildItems, WorldMap_ApplyProgressInfo, WorldMap_RefreshLocation, EventSlot_LoadTrack, MusicSlot_FetchRecord, Tavern_HasNewEntries

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Closes the tavern and brings the town menu back.

## Behavior

- V: pops the menu, builds the town menu's rows again (TownMenu_BuildItems), starts track 27 and opens the town's menu (Tavern_HasNewEntries). It does so for the place 0x140D493E8 whatever it is: after a tavern opened on a battlefield's place a town menu stands there (seen live 2026-12-31).
- V: at its end it clears the bits 0x408 and 0x800 of dword 0x1437FC2C0 and takes the map's checkpoint (WorldCheckpoint_Take): what was done in the tavern is kept.
- V: with the world map set up (bit 0 of dword 0x141D32E14) it first runs WorldMap_ApplyProgressInfo and WorldMap_RefreshLocation for places 0 to 46, so a new errand's mark is on the map at once.

## State touched

- Calls: [WorldMenu_RunTopCloseHook](WorldMenu_RunTopCloseHook.md), [TownMenu_BuildItems](TownMenu_BuildItems.md), [WorldMap_ApplyProgressInfo](WorldMap_ApplyProgressInfo.md), [WorldMap_RefreshLocation](WorldMap_RefreshLocation.md), [EventSlot_LoadTrack](EventSlot_LoadTrack.md), [MusicSlot_FetchRecord](MusicSlot_FetchRecord.md), [Tavern_HasNewEntries](Tavern_HasNewEntries.md)

## Open questions

None recorded.
