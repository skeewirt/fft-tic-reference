# RoadWayPoint

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One way point of a world-map road: its position, the heading of the stretch that starts there and that stretch's walk length.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="x"></a>`0x0` | x | `int16` | V | Map x of the point (the figure's start or end position). |
| <a id="y"></a>`0x2` | y | `int16` | V | Map y of the point. |
| <a id="unread"></a>`0x4` | unread | `uint16` | V | Read by no code (the walk loaders take x, y, heading and length only). |
| <a id="heading"></a>`0x6` | heading | `uint16` | V | Direction of the stretch to the next point in 1/4096 of a turn, low 12 bits used; walked the other way the heading is this value minus 2048 (mod 4096), taken from the earlier point. |
| <a id="walk_length"></a>`0x8` | walk_length | `uint32` | V | Length of the stretch to the next point in steps; the walk takes 2 x this many frames while the world-map screen is not shown (stock rows keep the high half 0; a larger value makes the stretch extremely long). |

## Behavior

- V: the walker interpolates the figure position as start + (end - start) x step counter / (2 x walk_length) (WorldWalk_RunTask).
- V: the figure's animation id is ((heading + 256) >> 9 & 7) + 2 x (flags & 4 | 8) (WorldWalk_UpdateFigure): the heading is rounded to one of eight directions.

## Referenced by

- Read by: [WorldWalk_StartSegment](../functions/WorldWalk_StartSegment.md)

## Notes

Backward walks use the previous point's heading and length (WorldWalk_StartSegment).

## Open questions

None recorded.
