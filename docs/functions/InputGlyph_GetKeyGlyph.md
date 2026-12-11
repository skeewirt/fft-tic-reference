# InputGlyph_GetKeyGlyph

- **Address:** `0x1400F6C58`
- **Area:** [Input](../areas/input.md)
- **Prototype:** `int InputGlyph_GetKeyGlyph(unsigned int key)`
- **Callers:** InputGlyph_AppendPadButton, sub_1400F81CC, sub_1400F8240, UIAddonFFTOConfig_OnEvent, sub_140192708, sub_140193F24
- **Callees:** sub_1400F6B5C, UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the glyph id of a button's key for the connected device's layout kind.

## Behavior

- V: calls sub_1400F6B5C at 0x1400F6C5E to get the UIKeyboardKeyIcon key (0 stays 0).
- V: UITable_GetRowByKey(0x14C = 332, key) at 0x1400F6C70; row +4 (icon_id) is loaded at 0x1400F6C7A and returned; a missing row returns 0.

## State touched

- Calls: [sub_1400F6B5C](sub_1400F6B5C.md), [UITable_GetRowByKey](UITable_GetRowByKey.md)
- Reads: [g_InputModule](../globals/g_InputModule.md)

## Referenced by

- Observed behaviours: [UIKeyDefineIsAPerDeviceGlyphTable](../behaviors/UIKeyDefineIsAPerDeviceGlyphTable.md)

## Notes

Name is ours. InputGlyph_AppendId writes the glyph escape followed by this id, so the value is a glyph id, not text.

## Open questions

None recorded.
