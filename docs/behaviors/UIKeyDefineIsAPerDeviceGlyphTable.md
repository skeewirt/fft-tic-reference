# UIKeyDefineIsAPerDeviceGlyphTable

- **Kind:** observed behaviour
- **Scope:** engine (UIKeyDefine, UIKeyboardKeyIcon, UIKeyboardLayout)
- **Area:** [Input](../areas/input.md)
- **Affects:** [sub_1400F6B5C](../functions/sub_1400F6B5C.md), [InputGlyph_GetKeyGlyph](../functions/InputGlyph_GetKeyGlyph.md), [InputModule_RefreshKeyboardLayout](../functions/InputModule_RefreshKeyboardLayout.md), [KeyBinding_TryAcceptKey](../functions/KeyBinding_TryAcceptKey.md), [InputGlyph_AppendPadButton](../functions/InputGlyph_AppendPadButton.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

UIKeyDefine is the input-binding table: the row key is the button id, +0x1C says whether the action can be rebound, and the four dwords at +0x0C..+0x18 give one UIKeyboardKeyIcon key per input-device layout kind.

## Behavior

- V: the layout kind is not a per-action value: InputModule_RefreshKeyboardLayout stores it once from the connected device's id (the matching UIKeyboardLayout row's layout_id) at g_InputModule +13726; the same button therefore shows a different glyph on kinds 2, 3 and 4 (registry InputLayoutKind).
- V: the glyph chain is UIKeyDefine column -> UIKeyboardKeyIcon key -> icon_id (+4) -> InputGlyph_AppendId writes the glyph escape and the id; GUIWidget_FindKeyIconImage maps an icon id of 1100..1265 back to its row key to find the layout resource.
- V: the stock values lie inside UIKeyboardKeyIcon's keys 0..166; key 0 exists but both its fields are 0, so a 0 in a UIKeyDefine column means 'no glyph' or a blank glyph (not told apart).
- V: UIKeyDefine +0x1C (bindable) is tested at 0x14029EF7F (KeyBinding_TryAcceptKey) and 0x1401941D3; with 0 the key cannot be assigned.

## Open questions

? whether key 0 of UIKeyboardKeyIcon is a real glyph; ? which controller each layout kind is; ? what sub_1400F2550 rebuilds after a layout change.
