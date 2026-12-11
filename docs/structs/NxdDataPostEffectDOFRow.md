# NxdDataPostEffectDOFRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.post_effect_dof table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="near_range"></a>`0x8` | near_range | `float32` | V | Read in the code: The near depth bound, as an offset added to the camera focus distance (renderer+0x0FF0). The resulting world distance is the first of the four floats uploaded as pixel constants 0..3 of the depth-of-field shader, and it is eased from the old value over the row's transition time. Observed in the stock rows: -100 to 0.157, 21 distinct values. |
| <a id="far_range"></a>`0xC` | far_range | `float32` | V | Read in the code: The far depth bound, as an offset subtracted from the camera focus distance. The resulting world distance is the second of the four floats uploaded as pixel constants 0..3 of the depth-of-field shader. Observed in the stock rows: -0.03 to 0.175, 26 distinct values. |
| <a id="near_blur_rate"></a>`0x10` | near_blur_rate | `float32` | V | Read in the code: Blur gained per unit of depth beyond the near_range bound. The DOF pixel shader computes blur = (depth - near bound) x this value for a depth past that bound, and blur = (far bound - depth) x far_blur_rate for a depth short of the far bound; between the two bounds the blur is 0. The value reaches the shader through CharaRenderer_DofCocAndCompositePass as pixel constant cb0[0].z. Observed in the stock rows: 0 to 100, 18 distinct values. |
| <a id="far_blur_rate"></a>`0x14` | far_blur_rate | `float32` | V | Read in the code: Blur gained per unit of depth short of the far_range bound: the DOF pixel shader computes blur = (far bound - depth) x this value for a depth before that bound (pixel constant cb0[0].w). See near_blur_rate for the other side. Observed in the stock rows: 0 to 100, 23 distinct values. |
| <a id="blur_span"></a>`0x18` | blur_span | `int32` | V | Read in the code: An integer blur span: only the low byte is read, it is kept as an integer beside the four floats, rounded at each step of the depth-of-field transition, and then converted to float and uploaded as pixel constant 3 of the gaussian blur pass that blurs the depth-of-field source. Observed in the stock rows: 0 to 100, 11 distinct values. |

## Referenced by

- Described by tables: [NxdDataPostEffectDOF](../tables/NxdDataPostEffectDOF.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
