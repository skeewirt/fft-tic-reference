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
| <a id="bright_threshold"></a>`0x8` | bright_threshold | `float32` | V | Read in the code: Brightness threshold of the glare: the bright-pass shader keeps the part of a pixel's luminance (Rec. 709 weights) above this value times the glare scale (pixel constants cb0[0].y x cb0[0].x). Observed in the stock rows: 0 to 1, 14 distinct values. |
| <a id="bright_cap"></a>`0xC` | bright_cap | `float32` | V | Read in the code: Upper limit of the brightness the glare bright pass passes on, in the same scale as bright_threshold (cb0[0].z x cb0[0].x). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="chain_spread"></a>`0x10` | chain_spread | `float32` | V | Read in the code: A spread factor for the glare blur chain: when the interpolated value changes, the chain rebuild is triggered (0x1400D23EC compare) and each of the sixteen chain levels gets this value times 0.25 as its offset/step, so it sets how far each blur level reaches. Observed in the stock rows: 0 to 1, 15 distinct values. |
| <a id="blur_radius"></a>`0x14` | blur_radius | `float32` | V | Read in the code: Radius of the glare blur: the blur pixel shader turns it into an integer (0 to 100) that picks the kernel from its 1010-entry weight table. Stock rows use 100, 90, 55 and 0. Observed in the stock rows: 0 to 100, 4 distinct values. |

## Referenced by

- Described by tables: [NxdDataPostEffectGlare](../tables/NxdDataPostEffectGlare.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
