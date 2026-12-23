# WorldMap_BeginAction

- **Address:** `0x1402D0538`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `char WorldMap_BeginAction(int *menuRecord)`
- **Callers:** WorldMap_RunSettlementActions, WorldMap_ScreenInput, WorldMenu_RunTopCloseHook, WorldMap_StartAfterSetUp, sub_140345FE4, sub_1403793DC
- **Callees:** WorldMapAgent_IsMapShown, sub_140158BEC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Readies the world map before an action starts (a message shown, a road growing): resets the map menu's step words.

## Behavior

- V: clears the dwords 0x140D4C930, 0x140D4B998, 0x140D4C940 and 0x140D4B9A8 and sets dword +20 of the menu's window entry (0x140D4C4B0 + 36 x kind, the kind = the record's first dword) to 10.
- V: when the Enhanced map is shown (WorldMapAgent_IsMapShown) and the agent's state +228 is 0 or 1 it calls sub_140158BEC(agent, 0).

## State touched

- Calls: [WorldMapAgent_IsMapShown](WorldMapAgent_IsMapShown.md)

## Referenced by

- Called by: [WorldMap_StartAfterSetUp](WorldMap_StartAfterSetUp.md)

## Notes

The code addresses the window entries' dword +20 directly (0x140D4C4C4).

## Open questions

? what the cleared dwords count.
