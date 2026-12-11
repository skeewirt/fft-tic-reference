# NxdDataPostEffectGlareRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.post_effect_glare table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="unknown08"></a>`0x8` | unknown08 | `float32` | ? | Not decoded. Observed in the stock rows: 0 to 1, 14 distinct values. |
| <a id="unknown0c"></a>`0xC` | unknown0c | `float32` | ? | Not decoded. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="chain_spread"></a>`0x10` | chain_spread | `float32` | V | Read in the code: A spread factor for the glare blur chain: when the interpolated value changes, the chain rebuild is triggered (0x1400D23EC compare) and each of the sixteen chain levels gets this value times 0.25 as its offset/step, so it sets how far each blur level reaches. Observed in the stock rows: 0 to 1, 15 distinct values. |
| <a id="unknown14"></a>`0x14` | unknown14 | `float32` | ? | Not decoded. Observed in the stock rows: 0 to 100, 4 distinct values. |

## Referenced by

- Described by tables: [NxdDataPostEffectGlare](../tables/NxdDataPostEffectGlare.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

? 3 of 6 columns not decoded.
