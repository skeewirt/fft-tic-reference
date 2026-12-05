# UIFontSetRuntimeRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 80 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The in-memory form of one UIFontSet row (table 21): 80 bytes, built by GUIFontTable_Load from the row's defaults (UIFontSetRow_Default) and the table record, kept in the font table's vector. The text drawer copies it into the shader palette block of every text node.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="font_type"></a>`0x0` | font_type | `int32` | V | Font type for Japanese and the default language (record +0x04); the font type for each other language group sits at +0x44 and +0x48..+0x4A. |
| <a id="fill_threshold"></a>`0x4` | fill_threshold | `float` | V | Fill threshold T (record +0x08): the palette's +64 entry; multiplied by bold_weight for bold runs. |
| <a id="fill_color"></a>`0x8` | fill_color | `uint32` | V | Fill colour (record +0x54), the palette's +128 colour. |
| <a id="outline_width"></a>`0xC` | outline_width | `float` | V | Outline width C (record +0x0C): the palette's +68 entry. |
| <a id="outline_color"></a>`0x10` | outline_color | `uint32` | V | Outline colour (record +0x58): the palette's +144 colour. |
| <a id="glow_strength"></a>`0x14` | glow_strength | `float` | V | Glow strength (record +0x10): the palette's +72 entry. |
| <a id="glow_additive"></a>`0x18` | glow_additive | `float` | V | Glow additive weight (record +0x14); the palette stores 1 minus it at +188. |
| <a id="glow_color"></a>`0x1C` | glow_color | `uint32` | V | Glow colour (record +0x5C): the palette's +160 colour. |
| <a id="shadow_threshold"></a>`0x20` | shadow_threshold | `float` | V | Shadow edge (record +0x18): the palette's +88 entry. |
| <a id="shadow_softness"></a>`0x24` | shadow_softness | `float` | V | Shadow softness (record +0x1C): the palette's +92 entry. |
| <a id="shadow_color"></a>`0x28` | shadow_color | `uint32` | V | Shadow colour (record +0x60): the palette's +112 colour. |
| <a id="shadow_offset_x"></a>`0x2C` | shadow_offset_x | `float` | V | Shadow offset x (record +0x20), multiplied by 64 for the palette's +80 entry. |
| <a id="shadow_offset_y"></a>`0x30` | shadow_offset_y | `float` | V | Shadow offset y (record +0x24), multiplied by 64 for the palette's +84 entry. |
| <a id="edge_softness"></a>`0x34` | edge_softness | `float` | V | Edge softness, 0.1 in every row: not copied from the record, the default stays (palette +96). |
| <a id="five_tap_switch"></a>`0x38` | five_tap_switch | `float` | V | Five-tap blur switch, 1.0 in every row: not copied from the record, the default stays (palette +100). |
| <a id="bold_weight"></a>`0x3C` | bold_weight | `float` | V | Factor on the threshold for runs flagged bold (record +0x30). |
| <a id="italic_slant"></a>`0x40` | italic_slant | `float` | V | Italic shear of a glyph quad (record +0x34), copied to the renderer's +9524. |
| <a id="font_type_latin"></a>`0x44` | font_type_latin | `uint8` | V | Font type for English, French and German (record byte +0x38). |
| <a id="font_type_zh_hans"></a>`0x48` | font_type_zh_hans | `uint8` | V | Font type for Simplified Chinese (record byte +0x48). |
| <a id="font_type_zh_hant"></a>`0x49` | font_type_zh_hant | `uint8` | V | Font type for Traditional Chinese (record byte +0x4C). |
| <a id="font_type_ko"></a>`0x4A` | font_type_ko | `uint8` | V | Font type for Korean (record byte +0x50). |

## Behavior

- V: the record columns +0x00, +0x28, +0x2C, +0x3C, +0x40 and +0x44 are copied nowhere (disassembly 0x1403D9793..0x1403D988C).
- V: GUIFontSlots_LoadUsedFonts reads the record's font type columns (not this row) to decide which font resources to open.

## Referenced by

- Observed behaviours: [SdfPaletteSlotMeaning](../behaviors/SdfPaletteSlotMeaning.md)
- Read by: [GUIFontSlots_LoadUsedFonts](../functions/GUIFontSlots_LoadUsedFonts.md)
- Written by: [GUIFontTable_Load](../functions/GUIFontTable_Load.md)

## Notes

Names are ours. The nxd column names are in the generated UIFontSet structure.

## Open questions

None recorded.
