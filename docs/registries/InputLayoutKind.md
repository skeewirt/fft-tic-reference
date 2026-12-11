# InputLayoutKind

- **Kind:** registry
- **Area:** [Input](../areas/input.md)
- **Resolved by:** [InputModule_RefreshKeyboardLayout](../functions/InputModule_RefreshKeyboardLayout.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The input-device layout kind (g_InputModule byte +13726): which UIKeyDefine glyph column sub_1400F6B5C reads.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="kind_2"></a>2 | `kind_2` | `UIKeyDefine +0x10` | V | ui_keyboard_key_icon_2 (0x1400F6C4B). |
| <a id="kind_3"></a>3 | `kind_3` | `UIKeyDefine +0x14` | V | ui_keyboard_key_icon_3 (0x1400F6C30). |
| <a id="kind_4"></a>4 | `kind_4` | `UIKeyDefine +0x18` | V | ui_keyboard_key_icon_4 (0x1400F6C15). |
| <a id="other"></a>0 | `other` | `UIKeyDefine +0x0C` | V | Any other value (including 0 and 1): the default column ui_keyboard_key_icon (0x1400F6BFA). |

## Behavior

- V: the byte is the matched UIKeyboardLayout row's layout_id (+0x0C), chosen from the connected device's '#%08X' id (row 0 is the fallback).

## Notes

Which kinds are which controllers was not read.

## Open questions

None recorded.
