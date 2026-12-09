# WorldMapScreen_SetRoute

- **Address:** `0x140157D74`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldMapScreen_SetRoute(void *screen, int route, int flag)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Records the route being opened on the world-map screen.

## Behavior

- V: screen +3284 = route, +3296 = flag, +3288 = Route town (+8) when the flag is set, else town_2 (+0xC).
- V: the route id is the key of the Route table (97) and of MapRouteTable (98); +3292 is set to 1 (the walk starts at waypoint 1, waypoint 0 being the start town) and +3280 to 2 when it was 0 (WorldMapScreen_StepRouteWalk then walks).
- V: +3288 is -1 when the Route row is missing.

## Referenced by

- Observed behaviours: [WorldMapRouteWalkFollowsMapRouteTable](../behaviors/WorldMapRouteWalkFollowsMapRouteTable.md)

## Notes

Callers WorldMap_TravelOrStartEvent and sub_1402482F8; the walk itself is WorldMapScreen_StepRouteWalk.

## Open questions

None recorded.
