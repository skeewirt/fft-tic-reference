# RoadRecord

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One road of the world map as the executable stores it: a four-byte header followed by its way points. The 51 records are reached only through a pointer table (one qword per road index).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="point_count"></a>`0x0` | point_count | `uint8` | V | Number of way points; the walk has point_count - 1 stretches (WorldWalk_StartSegment returns it minus 1). |
| <a id="location_a"></a>`0x1` | location_a | `uint8` | V | Location number at the first end (read by WorldRoute_Search, SortieConfirm_Open, WorldRoad_FindByTowns). |
| <a id="location_b"></a>`0x2` | location_b | `uint8` | V | Location number at the last end. |
| <a id="length"></a>`0x3` | length | `uint8` | V | Read by WorldRoute_Search as the road's length (header +3). |
| <a id="points"></a>`0x4` | points | `RoadWayPoint[point_count]` | V | The way points, 12 bytes each, from +4. |

## Behavior

- V: readers of the pointer table: WorldRoute_Search (header +1..+3), SortieConfirm_Open (+1, +2), WorldRoad_FindByTowns (+0..+2; its own point copy uses another table), WorldWalk_StartSegment (the points).

## Referenced by

- Read by: [WorldWalk_StartSegment](../functions/WorldWalk_StartSegment.md)

## Notes

The table rows exe.worldmap.roads (the header) and exe.worldmap.road_way_points (the points) describe the same record; the gaps between road blocks hold other data (read by two unrelated routines), none of it inside a road block.

## Open questions

None recorded.
