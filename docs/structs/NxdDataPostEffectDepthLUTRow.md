# NxdDataPostEffectDepthLUTRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 40 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.post_effect_depth_lut table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="tint_depth_high"></a>`0x8` | tint_depth_high | `float32` | V | Read in the code: The depth at and beyond which the high tint (high_tint_r/g/b) is applied in full. The circle-of-confusion pixel shader writes z = saturate((this - depth) / (this - tint_depth_low)) for a depth below it and 0 otherwise; the composite shader multiplies the scene colour by lerp(high tint, low tint, z). Observed in the stock rows: 0.498 to 1, 19 distinct values. |
| <a id="tint_depth_low"></a>`0xC` | tint_depth_low | `float32` | V | Read in the code: The depth at and below which the low tint (low_tint_r/g/b) is applied in full; between tint_depth_low and tint_depth_high the two tints are mixed linearly by depth. Observed in the stock rows: 0 to 0.561, 20 distinct values. |
| <a id="high_tint_r"></a>`0x10` | high_tint_r | `float32` | V | Read in the code: Red factor of the tint the scene colour is multiplied by at depths at or beyond tint_depth_high. Uploaded as 2 x value x the renderer's red channel scale (pixel constant 1). Observed in the stock rows: 0 to 0.834, 23 distinct values. |
| <a id="high_tint_g"></a>`0x14` | high_tint_g | `float32` | V | Read in the code: Green factor of the high tint (pixel constant 2); see high_tint_r. Observed in the stock rows: 0.063 to 0.7, 23 distinct values. |
| <a id="high_tint_b"></a>`0x18` | high_tint_b | `float32` | V | Read in the code: Blue factor of the high tint (pixel constant 3); see high_tint_r. Observed in the stock rows: 0.26 to 0.762, 21 distinct values. |
| <a id="low_tint_r"></a>`0x1C` | low_tint_r | `float32` | V | Read in the code: Red factor of the tint the scene colour is multiplied by at depths at or below tint_depth_low. Uploaded as 2 x value x the renderer's red channel scale (pixel constant 20). Observed in the stock rows: 0 to 0.735, 24 distinct values. |
| <a id="low_tint_g"></a>`0x20` | low_tint_g | `float32` | V | Read in the code: Green factor of the low tint (pixel constant 21); see low_tint_r. Observed in the stock rows: 0.136 to 0.619, 24 distinct values. |
| <a id="low_tint_b"></a>`0x24` | low_tint_b | `float32` | V | Read in the code: Blue factor of the low tint (pixel constant 22); see low_tint_r. Observed in the stock rows: 0 to 0.742, 21 distinct values. |

## Referenced by

- Described by tables: [NxdDataPostEffectDepthLUT](../tables/NxdDataPostEffectDepthLUT.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
