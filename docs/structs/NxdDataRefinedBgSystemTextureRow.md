# NxdDataRefinedBgSystemTextureRow

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.refined_bg_system_texture table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="texture_names"></a>`0x8` | texture_names | `string (int32 offset)[] {int32 offset; uint32 count}` | V | Read in the code: List of texture names; the element at index manager[12732] is formatted into 'bg/textures/%03d/%s.tga' and opened as one of the eight system textures (a zero offset or an empty name falls back to 'bg/textures/lut_chara.tga'). Observed in the stock rows: 81 distinct values. |
| <a id="texture_names_2"></a>`0x10` | texture_names_2 | `string (int32 offset)[] {int32 offset; uint32 count}` | V | Read in the code: The second texture-name list; the element at index manager[12734] (= the battle layer value - 1) is used instead of the +8 list when manager[12733] is non-zero. Observed in the stock rows: 9 distinct values. |

## Referenced by

- Described by tables: [NxdDataRefinedBgSystemTexture](../tables/NxdDataRefinedBgSystemTexture.md)
- Observed behaviours: [UnitLightPictures](../behaviors/UnitLightPictures.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
