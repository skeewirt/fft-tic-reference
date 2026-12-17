# NxdDataRefinedBgMeshPolygonRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_mesh_polygon table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="kind"></a>`0x4` | kind | `int32` | V | Read in the code: Polygon kind code that selects which of the four per-layer override arrays the row writes: 32, 40, 52 and 60 are the four accepted values, anything else writes nothing. Observed in the stock rows: 0 to 60, 3 distinct values. |
| <a id="polygon_index"></a>`0x8` | polygon_index | `int32` | V | Read in the code: Index of the polygon inside the chosen per-layer override array; the write only happens when the index is below that array's stored maximum and the array slot receives the row's 16-bit value. Observed in the stock rows: 0 to 716, 489 distinct values. |
| <a id="layer"></a>`0xC` | layer | `int32` | V | Read in the code: Map layer index (below 9) of the polygon; it strides the override arrays by 607784 bytes per layer. Observed in the stock rows: 0 in every row. |
| <a id="refined_bg_mesh_polygon_cond"></a>`0x10` | refined_bg_mesh_polygon_cond | `int32` | M | Measured over every stock row: Every value is a key of nxd.RefinedBgMeshPolygonCond. Observed in the stock rows: 0 to 78, 79 distinct values. |
| <a id="override_value"></a>`0x14` | override_value | `int32` | V | Read in the code: The 16-bit value stored into the per-polygon override array at the row's kind, layer and index. Observed in the stock rows: 0 to 65535, 15 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedBgMeshPolygon](../tables/NxdDataRefinedBgMeshPolygon.md)
- Observed behaviours: [MapFacesAreNamedByPlace](../behaviors/MapFacesAreNamedByPlace.md), [MapFacesAreSortedIntoDepthSteps](../behaviors/MapFacesAreSortedIntoDepthSteps.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
