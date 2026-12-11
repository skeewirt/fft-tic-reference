# InputModule

- **Kind:** structure
- **Area:** [Input](../areas/input.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UI input module (g_InputModule): device state, the 256 action rows and the binding settings. Only the fields read for the key-assignment table are listed.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="device_state"></a>`0x8` | device_state | `bytes` | V | A copy of the device state. |  |
| <a id="key_states"></a>`0x240` | key_states | `uint32[]` | V | Key states at +576 + 4 * key code; bit 0 = down. Keys 16, 17 and 18 (Shift, Ctrl, Alt) are read directly at +640, +644 and +648 (InputKey_ReadBinding). |  |
| <a id="action_rows"></a>`0x550` | action_rows | `InputActionRow[256]` | V | The action rows at +1360, 48 bytes each; the row index is the UIKeyAssign key. |  |
| <a id="bindings_changed"></a>`0x3568` | bindings_changed | `uint8` | V | Set to 1 by InputRows_ApplyPadLayout (+13672). | [InputRows_ApplyPadLayout](../functions/InputRows_ApplyPadLayout.md) |
| <a id="input_mode"></a>`0x3580` | input_mode | `uint8` | V | 0 = pad, 1 = keyboard (+13696): InputGlyph_AppendPadButton and the guide bar pick glyphs by it. |  |
| <a id="context_mask"></a>`0x3598` | context_mask | `uint32` | V | Active input contexts (+13720), written once with 0x15 by InputModule_Init (registry InputContext). | [InputModule_Init](../functions/InputModule_Init.md) |
| <a id="pad_layout"></a>`0x359C` | pad_layout | `uint8` | V | Pad layout number (+13724) given to InputRows_ApplyPadLayout: 0 or 1 in practice. | [InputRows_ApplyPadLayout](../functions/InputRows_ApplyPadLayout.md), [InputRows_Rebuild](../functions/InputRows_Rebuild.md) |
| <a id="glyph_set"></a>`0x359D` | glyph_set | `uint8` | V | Byte at +13725: when it changes InputRows_Rebuild swaps the keyboard glyph set. |  |
| <a id="layout_kind"></a>`0x359E` | layout_kind | `uint8` | V | Input-device layout kind (+13726), stored by InputModule_RefreshKeyboardLayout from the connected device's UIKeyboardLayout row; 2, 3 and 4 select the UIKeyDefine glyph column +0x10 / +0x14 / +0x18, any other value +0x0C (registry InputLayoutKind). |  |
| <a id="rebuilt_flag_a"></a>`0x359F` | rebuilt_flag_a | `uint8` | V | Set to 1 by InputRows_Rebuild (+13727); its reader was not followed. |  |
| <a id="ui_flag_35a0"></a>`0x35A0` | ui_flag_35a0 | `uint8` | V | Byte at +13728: when set, UIAddon_ApplyRowToWidget marks a widget (+0x4F) whose UIAddon row +0x1C is 0 (? what sets it). |  |
| <a id="rebuilt_flag_b"></a>`0x35A2` | rebuilt_flag_b | `uint8` | V | Set to 1 by InputRows_Rebuild (+13730); its reader was not followed. |  |
| <a id="last_device_id"></a>`0x35A8` | last_device_id | `uint32` | V | The last connected device id (+13736); InputModule_RefreshKeyboardLayout re-picks the layout kind when it changes. |  |

## Behavior

- V: InputRows_Rebuild is called by UI_FrameUpdate; it rebuilds the pad and key bindings of every row.

## Notes

Offsets in decimal as the code uses them: +576, +640, +1360, +13672, +13696, +13720, +13724, +13725, +13727, +13730. Row layout: struct InputActionRow.

## Open questions

? the other fields.
