# NxdDataUIFontTypeRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_font_type table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="path"></a>`0x4` | path | `string (int32 offset)` | M | Measured over every stock row: File paths. Observed in the stock rows: 15 distinct values, 5 empty. |
| <a id="baseline"></a>`0x8` | baseline | `float32` | V | Read in the code: The font's baseline as a fraction of the text size in 1/64 units: each glyph is placed value/64 x size x glyph scale below the top of its line. Observed in the stock rows: 0 to 56, 5 distinct values. |
| <a id="glyph_scale"></a>`0xC` | glyph_scale | `float32` | V | Read in the code: Scale of every glyph of this font (multiplies the glyph's drawn size and its advance); the value used unless the font table's alternate flag is set. Observed in the stock rows: 1 in every row. |
| <a id="glyph_scale_2"></a>`0x10` | glyph_scale_2 | `float32` | V | Read in the code: The alternate glyph scale, used instead of glyph_scale when the font table's flag byte (+40) is set. Observed in the stock rows: 1 in every row. |
| <a id="letter_spacing"></a>`0x14` | letter_spacing | `float32` | V | Read in the code: Extra horizontal space after each glyph, as a fraction of the text size (added to the x of every glyph after the first of a line, together with the node's own spacing). Observed in the stock rows: 0 in every row. |

## Referenced by

- Described by tables: [NxdDataUIFontType](../tables/NxdDataUIFontType.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
