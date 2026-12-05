# WorldRoad_FindByTowns

- **Address:** `0x140341B64`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int WorldRoad_FindByTowns(int townA, int townB)`
- **Callers:** WorldMap_StartRoadAnimation
- **Callees:** Fixed_Sqrt

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the road between two towns and prepares its animation data.

## Behavior

- V: finds the road (0..50) of tbl_WorldmapRoads whose end bytes +1 / +2 equal (townA, townB), or (townB, townA) with the reverse flag 2 set in word_140D4B890.
- V: stores the road in word_140D4B892 and sets bit 1; for roads below 48 it copies the road's point list (tbl_WorldmapRoadPointLists) and the per-segment lengths (Fixed_Sqrt(dx^2 + dy^2) >> 5) into word_140D4B8BA.. and word_140D4B898..

## State touched

- Calls: [Fixed_Sqrt](Fixed_Sqrt.md)
- Reads: [RoadPointList](../structs/RoadPointList.md)
- Writes: [g_WorldRoadAnimFlags](../globals/g_WorldRoadAnimFlags.md)

## Referenced by

- Appears in flows: [WorldMapRoadOpenOrClose](../flows/WorldMapRoadOpenOrClose.md)
- Called by: [WorldMap_StartRoadAnimation](WorldMap_StartRoadAnimation.md)

## Open questions

None recorded.
