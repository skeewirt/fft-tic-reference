# WorldMap_OnBecomeTop

- **Address:** `0x1402D04B8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_OnBecomeTop(int *menuRecord)`
- **Callers:** WorldMenu_RunTopOpenHook
- **Callees:** EventVar_Read, WorldMap_RunSettlementActions

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs when the world map is the top menu again, for example when the main menu closes over it: reads the gil anew and looks for an action to run.

## Behavior

- V: sets dword 0x140D49420 = 1, clears dword +20 of the menu's window entry and stores event variable 44 (gil) in dword 0x140D40A98.
- V: when bit 0x10 of the entry of kind [0x140D4B964] is set it clears it there and in the entry of kind [0x140D4B994], clears bits 1 and 23 of dword 0x1437FC2C0 and sets the redraw word 0x141D32E14.
- V: ends with WorldMap_RunSettlementActions, so a road opened by a condition grows as soon as a menu is closed.

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [WorldMap_RunSettlementActions](WorldMap_RunSettlementActions.md)

## Open questions

None recorded.
