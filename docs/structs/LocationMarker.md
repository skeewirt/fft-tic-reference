# LocationMarker

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the LocationMarkerOffsets table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="x"></a>`0x0` | x | `int16` | I | x offset of the location marker |
| <a id="mark_a"></a>`0x2` | mark_a | `uint8` | V | a 3-state location class (0, 1, 2 in stock): 2 minus it goes to Town_IsMarked and picks the marker sprite page (106 or 107); copied to marker record +0 |
| <a id="mark_b"></a>`0x3` | mark_b | `uint8` | V | copied to marker record +4; not read again by WorldMap_InitLocations (no effect found) |
| <a id="y"></a>`0x4` | y | `int16` | I | y offset of the location marker |
| <a id="pad"></a>`0x6` | pad | `uint16` | V | never read (always 0) |

## Referenced by

- Described by tables: [LocationMarkerOffsets](../tables/LocationMarkerOffsets.md)

## Open questions

None recorded.
