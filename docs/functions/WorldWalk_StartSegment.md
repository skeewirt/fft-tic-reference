# WorldWalk_StartSegment

- **Address:** `0x140341A0C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int WorldWalk_StartSegment(WorldWalkState *walker, int road_word, int segment)`
- **Callers:** WorldWalk_RunTask (two sites), WorldMap_TravelOrStartEvent (the trip starter)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads one stretch of a world-map road (the way point at index segment to the next one) into the walker: its two end points, heading and length, in either direction.

## Behavior

- V: walker +4 = the road index (low byte of road_word); bit 1 of the walker's flag dword = the direction (bit 8 of road_word); the road record is the entry of the road pointer table for that index.
- V: forward (bit clear): walker +104 = the record's location a (+1), +108 = location b (+2); start point (+128 / +130) = way point[segment] x / y, end point (+136 / +138) = way point[segment + 1] x / y, +132 and +140 = 0, +120 = a copy of +128 (eight bytes); +112 = way point[segment].heading (u16); +20 = 2 x way point[segment].length.
- V: backward (bit set): +104 / +108 are swapped (a goes to +108, b to +104); start = way point[count - 1 - segment], end = the way point before it; +112 = (that earlier point's heading - 2048) & 0xFFF; +20 = 2 x that earlier point's length.
- V: +16 (the step counter) = 0. Returns the point count - 1 (the number of stretches).
- V: the road record is {+0 way point count, +1 town A, +2 town B, +3 travel cost} followed by 12-byte way points (x i16, y i16, a word at +4, the heading word at +6, a dword at +8); the last point of a segment is found at +4 + 12 x (count - 1).

## State touched

- Reads: [RoadRecord](../structs/RoadRecord.md), [RoadWayPoint](../structs/RoadWayPoint.md)
- Writes: [g_WorldWalkState](../globals/g_WorldWalkState.md)

## Referenced by

- Appears in flows: [WorldMapWalkAlongARoad](../flows/WorldMapWalkAlongARoad.md)
- Called by: [WorldMap_TravelOrStartEvent](WorldMap_TravelOrStartEvent.md), [WorldWalk_RunTask](WorldWalk_RunTask.md)

## Notes

Reads the road record structure (RoadRecord / RoadWayPoint). The 'walker' is the world-map walk state block (g_WorldWalkState). The record's per-point length is a dword (+8); stock values fit 16 bits, the high half is the table's unnamed second halfword.

## Open questions

? what WorldMap_TravelOrStartEvent sets besides the call.
