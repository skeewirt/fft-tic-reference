# WorldMapMarkerRecord

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 52 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One of the 48 marker records (base unk_140D4AFD0) that WorldMap_InitLocations builds from the rows of LocationMarkerOffsets.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="location_class"></a>`0x0` | location_class | `uint32` | V | Row byte +2: a 3-state class (0, 1 or 2 in stock). 2 minus it is passed to Town_IsMarked at two sites. |
| <a id="row_byte_3"></a>`0x4` | row_byte_3 | `uint32` | V | Row byte +3; not read again by WorldMap_InitLocations. |
| <a id="x_offset"></a>`0x8` | x_offset | `int16` | V | Row word +0 (the signed x offset of the marker). |
| <a id="y_offset"></a>`0xA` | y_offset | `int16` | V | Row word +4 (the signed y offset). |
| <a id="sprite_page_id"></a>`0x10` | sprite_page_id | `uint32` | V | 107 minus (2 - location class is non-zero): 106 or 107. |

## Behavior

- V: only rows 0..42 of the table are used: rows 43..46 are visited and skipped, row 47 is skipped explicitly; the rest of the 52 bytes was not read.

## Notes

Partial. Sheet: WorldMap_InitLocations.

## Open questions

? the other fields of the record.
