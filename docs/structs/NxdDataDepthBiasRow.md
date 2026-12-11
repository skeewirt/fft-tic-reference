# NxdDataDepthBiasRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.depth_bias table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="bias"></a>`0x4` | bias | `int32` | V | Read in the code: The depth bias: EffectNxd_DepthBiasFloat converts it to float; the battle draw code (DrawList_Submit -> RenderState_SetDepthBias) divides it by 1000 and puts it into the render state's depth-bias words as a half float; seen live 2026-12-05 (row 2 = -240 read as -240.0 during Ifrit). Observed in the stock rows: -32000 to 0, 10 distinct values. |
| <a id="unknown08"></a>`0x8` | unknown08 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |

## Referenced by

- Described by tables: [NxdDataDepthBias](../tables/NxdDataDepthBias.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
