# GUIFontTable

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 48 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The singleton behind g_GUIFontTable: the vector of UIFontSetRuntimeRow records and one flag.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable"></a>`0x0` | vtable | `pointer` | V | Class vtable 0x140721C70; it holds only the destructor. |
| <a id="allocator"></a>`0x8` | allocator | `pointer` | V | Allocator. |
| <a id="rows_begin"></a>`0x10` | rows_begin | `pointer` | V | Start of the 80-byte row vector. |
| <a id="rows_end"></a>`0x18` | rows_end | `pointer` | V | End of the used rows. |
| <a id="rows_capacity"></a>`0x20` | rows_capacity | `pointer` | V | End of the allocation. |
| <a id="alt_glyph_scale"></a>`0x28` | alt_glyph_scale | `uint8` | V | When set, the layout uses UIFontType glyph_scale_2 (+0x10) instead of glyph_scale (+0xC). Written only at creation (0); no other write was found, so the alternate scale is not used in this build as far as found. |

## Behavior

- ?: a write through another pointer was not excluded by a full scan of the image.

## Referenced by

- Observed behaviours: [UIFontTypeColumnsInUse](../behaviors/UIFontTypeColumnsInUse.md)

## Notes

Instance: g_GUIFontTable (0x143CDAA48).

## Open questions

? whether anything ever sets the alternate glyph scale flag.
