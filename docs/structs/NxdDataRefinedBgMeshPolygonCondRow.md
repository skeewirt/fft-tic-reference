# NxdDataRefinedBgMeshPolygonCondRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_mesh_polygon_cond table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="state_values"></a>`0x8` | state_values | `int32[] {int32 offset; uint32 count}` | V | Read in the code: List of battle-state values for which the polygon row applies; a row whose condition list contains the current state value is applied, and a row whose list does not contain it is skipped. Observed in the stock rows: 78 distinct values. |
| <a id="default"></a>`0x10` | default | `int32` | V | Read in the code: A byte that makes the polygon row apply when there is no battle state value (state value <= 0); 0 skips the row in that case. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedBgMeshPolygonCond](../tables/NxdDataRefinedBgMeshPolygonCond.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
