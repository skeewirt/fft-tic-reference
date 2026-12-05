# NxdDataMapRouteTableRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.map_route_table table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="map_x"></a>`0x4` | map_x | `int32` | V | Read in the code: X position (world-map pixels) of one waypoint of a route; the walking marker moves toward it by at most a2 * 425.0 per call of the walk step. Observed in the stock rows: 624 to 3057, 180 distinct values. |
| <a id="map_y"></a>`0x8` | map_y | `int32` | V | Read in the code: Y position (world-map pixels) of one waypoint of a route (pair of map_x). Observed in the stock rows: 435 to 2068, 161 distinct values. |

## Referenced by

- Described by tables: [NxdDataMapRouteTable](../tables/NxdDataMapRouteTable.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
