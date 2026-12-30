# WorldMap_RefreshLocation

- **Address:** `0x140340FD0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_RefreshLocation(int place)`
- **Callers:** WorldMap_InitLocations, MenuCtl_Entry54, Tavern_Leave, sub_1402B340C, sub_1402CCEE0, sub_14039DA58
- **Callees:** Town_IsMarked, Errand_GetTownState, WorldMapNode_SetLocationState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the world map show a place as it is now: on the map or not, its errand mark, its story mark.

## Behavior

- V: does nothing for place 47. Builds the 16-byte state record WorldMapNode_SetLocationState takes: byte +8 = Town_IsMarked, dword +4 = Errand_GetTownState, byte +0 = 1, 2 or 3 when the place is the first, second or third of the story marks (three signed bytes at 0x1411A73F4), byte +9 = 1, except for the third mark while the second names a place (not negative, not 47): 0.
- V: applies it when the map screen exists (the agent's +64).
- V: the three mark bytes are tried in order, so when two marks name one place the later one (3 over 2 over 1) stands.

## State touched

- Calls: [Town_IsMarked](Town_IsMarked.md), [Errand_GetTownState](Errand_GetTownState.md), [WorldMapNode_SetLocationState](WorldMapNode_SetLocationState.md)

## Referenced by

- Called by: [MenuCtl_Entry54](MenuCtl_Entry54.md), [Tavern_Leave](Tavern_Leave.md), [sub_1402CCEE0](sub_1402CCEE0.md), [sub_14039DA58](sub_14039DA58.md)
- Observed behaviours: [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)

## Open questions

None recorded.
