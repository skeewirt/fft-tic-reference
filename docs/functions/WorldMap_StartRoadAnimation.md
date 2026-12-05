# WorldMap_StartRoadAnimation

- **Address:** `0x1402D19C8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_StartRoadAnimation(int townA, int townB, int direction)`
- **Callers:** WorldMap_RunSettlementActions
- **Callees:** WorldRoad_FindByTowns, WorldMapRoute_StartGrow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the animation that opens or closes a world-map road.

## Behavior

- V: WorldRoad_FindByTowns(townA, townB); on the shown map WorldMapRoute_StartGrow with the road and (direction == 0) as its direction.
- V: pushes screen 53 (MenuCtl_Entry53) with the record (townA, townB, direction, 1).

## State touched

- Calls: [WorldRoad_FindByTowns](WorldRoad_FindByTowns.md), [WorldMapRoute_StartGrow](WorldMapRoute_StartGrow.md)

## Referenced by

- Appears in flows: [WorldMapRoadOpenOrClose](../flows/WorldMapRoadOpenOrClose.md)
- Called by: [WorldMap_RunSettlementActions](WorldMap_RunSettlementActions.md)

## Open questions

None recorded.
