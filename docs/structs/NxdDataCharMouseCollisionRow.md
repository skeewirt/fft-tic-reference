# NxdDataCharMouseCollisionRow

- **Kind:** structure
- **Area:** [Unit rendering](../areas/unit-rendering.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.char_mouse_collision table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="width"></a>`0x8` | width | `float32` | V | Read in the code: The full width of the rotated mouse-hit rectangle around a unit's tile: the code halves it (row+8 * 0.5) and rotates the half-extent by the tile angle to build the left and right corners. Observed in the stock rows: 12 to 24, 6 distinct values. |
| <a id="top"></a>`0xC` | top | `float32` | V | Read in the code: The upward vertical extent of the mouse-hit rectangle: the row float is subtracted from the unit's screen y to place the near/top edge of the quad. Observed in the stock rows: 20 to 120, 8 distinct values. |
| <a id="bottom"></a>`0x10` | bottom | `float32` | V | Read in the code: The other vertical extent of the mouse-hit rectangle: the row float is subtracted from the unit's screen y to place the far/bottom edge of the quad. Observed in the stock rows: 0 to 20, 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataCharMouseCollision](../tables/NxdDataCharMouseCollision.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
