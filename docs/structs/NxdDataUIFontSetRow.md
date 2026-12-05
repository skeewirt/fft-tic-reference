# NxdDataUIFontSetRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 100 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_font_set table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_font_type"></a>`0x4` | ui_font_type | `int32` | M | Measured over every stock row: Every value is a key of nxd.UIFontType. Observed in the stock rows: 0 to 11, 8 distinct values. |
| <a id="fill_threshold"></a>`0x8` | fill_threshold | `float32` | V | Read in the code: The glyph fill threshold T of the SDF text shader: the letter edge is drawn where the distance field reads 0.75 - T/2, so a larger value makes the text heavier (bold runs use T x bold_weight). Observed in the stock rows: 0.465 to 0.7, 16 distinct values. |
| <a id="outline_width"></a>`0xC` | outline_width | `float32` | V | Read in the code: The width of the outline layer of the SDF text: the outline contour is drawn at 0.75 - (T + value)/2 and its coverage is capped at value x 64; 0 turns the outline off and then the outline colour is replaced by the fill colour. Observed in the stock rows: 0 to 1, 13 distinct values. |
| <a id="glow_strength"></a>`0x10` | glow_strength | `float32` | V | Read in the code: Strength of the glow layer: the glow coverage is smoothstep(saturate(d x value)) drawn in the glow colour behind the glyph; 0 = no glow (the glow colour is zeroed). Observed in the stock rows: 0 to 10, 12 distinct values. |
| <a id="glow_additive"></a>`0x14` | glow_additive | `float32` | V | Read in the code: How additive the glow is: the glow adds glow colour x coverage to the colour and glow coverage x (1 - value) to the alpha of the premultiplied output, so 0 = the glow covers what is behind, 1 = the glow only adds light. Observed in the stock rows: 0 to 1, 5 distinct values. |
| <a id="shadow_threshold"></a>`0x18` | shadow_threshold | `float32` | V | Read in the code: The edge of the shadow layer (the shadow pass draws the shadow colour where the distance field passes 0.75 - value/2, softened by shadow_softness); 0 or less = no shadow (the shadow colour is zeroed). Observed in the stock rows: 0 to 1.7, 12 distinct values. |
| <a id="shadow_softness"></a>`0x1C` | shadow_softness | `float32` | V | Read in the code: The width of the shadow layer's edge ramp (the shadow alpha rises over (d - edge) / (value / 2)). Observed in the stock rows: 0 to 2.4, 10 distinct values. |
| <a id="shadow_offset_x"></a>`0x20` | shadow_offset_x | `float32` | V | Read in the code: Horizontal offset of the shadow quad: value x 64 x the glyph scale, added to the shadow glyph's position. Observed in the stock rows: 0 to 0.102, 6 distinct values. |
| <a id="shadow_offset_y"></a>`0x24` | shadow_offset_y | `float32` | V | Read in the code: Vertical offset of the shadow quad: value x 64 x the glyph scale, added to the shadow glyph's position. Observed in the stock rows: 0 to 0.2, 8 distinct values. |
| <a id="unknown28"></a>`0x28` | unknown28 | `float32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0.1 in every row. |
| <a id="unknown2c"></a>`0x2C` | unknown2c | `float32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 1 in every row. |
| <a id="bold_weight"></a>`0x30` | bold_weight | `float32` | V | Read in the code: Factor applied to fill_threshold for glyph runs flagged bold (text tag 0xE000 / the node's bold byte), which makes bold runs heavier. Observed in the stock rows: 1 to 1.2, 3 distinct values. |
| <a id="italic_slant"></a>`0x34` | italic_slant | `float32` | V | Read in the code: The shear of glyph runs flagged italic: the top corners of each italic glyph quad move sideways by (glyph height) x value. Observed in the stock rows: 0.2 to 0.5, 4 distinct values. |
| <a id="ui_font_type_2"></a>`0x38` | ui_font_type_2 | `int32` | M | Measured over every stock row: Every value is a key of nxd.UIFontType. Observed in the stock rows: 0 to 11, 4 distinct values. |
| <a id="unknown3c"></a>`0x3C` | unknown3c | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown40"></a>`0x40` | unknown40 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown44"></a>`0x44` | unknown44 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_font_type_3"></a>`0x48` | ui_font_type_3 | `int32` | M | Measured over every stock row: Every value is a key of nxd.UIFontType. Observed in the stock rows: 0 to 13, 7 distinct values. |
| <a id="ui_font_type_4"></a>`0x4C` | ui_font_type_4 | `int32` | M | Measured over every stock row: Every value is a key of nxd.UIFontType. Observed in the stock rows: 0 to 15, 7 distinct values. |
| <a id="ui_font_type_5"></a>`0x50` | ui_font_type_5 | `int32` | M | Measured over every stock row: Every value is a key of nxd.UIFontType. Observed in the stock rows: 0 to 17, 7 distinct values. |
| <a id="fill_color"></a>`0x54` | fill_color | `uint32` | V | Read in the code: Colour of the glyph fill (ARGB, bytes R,G,B,A in memory order), used when the text node's fill colour mode is 1 (the set's colour alone) or 2 (draw colour x node colour x this). Observed in the stock rows: 4.2828e+09 to 4.29497e+09, 8 distinct values. |
| <a id="outline_color"></a>`0x58` | outline_color | `uint32` | V | Read in the code: Colour of the outline layer (ARGB), mixed with the node colour by the node's outline colour mode (node +268); replaced by fill_color when outline_width is 0. Observed in the stock rows: 0 to 4.29497e+09, 15 distinct values. |
| <a id="glow_color"></a>`0x5C` | glow_color | `uint32` | V | Read in the code: Colour of the glow layer (ARGB), mixed with the node colour by the node's glow colour mode (node +272); its alpha scales the glow. Observed in the stock rows: 2.14748e+09 to 4.29497e+09, 22 distinct values. |
| <a id="shadow_color"></a>`0x60` | shadow_color | `uint32` | V | Read in the code: Colour of the shadow layer (ARGB; its alpha is the shadow's opacity), mixed with the node colour by the node's shadow colour mode (node +276). Observed in the stock rows: 0 to 4.29135e+09, 21 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIFontSet](../tables/NxdDataUIFontSet.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
