# UIGadgetFFTOConfirmWindow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The yes / no confirm window gadget (constructor sub_14029C128; vtables 0x140717D58 at +0 and 0x140717DB0 at +16). ConfirmWindow_SetDialog fills it from a UIDialog row; the sound, flag and option columns of the row land at the offsets below. Offsets are the window's own, in bytes.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="root_node"></a>`0x18` | root_node | `pointer` | V | Root GUI node (set by ConfirmWindow_BindByName); the focus owner is at its +496. |
| <a id="guide_node"></a>`0x28` | guide_node | `pointer` | V | Guide bar node (read by ConfirmWindow_SetupGuide). |
| <a id="option_nodes"></a>`0x30` | option_nodes | `pointer[3]` | V | The three option nodes (+48..+64). |
| <a id="option_text_nodes"></a>`0x48` | option_text_nodes | `pointer[3]` | V | The three option text nodes (+72/+80/+88); their text id is +248. |
| <a id="dialog_row_id"></a>`0x178` | dialog_row_id | `int32` | V | The UIDialog row key shown (set by SetDialog). |
| <a id="cursor"></a>`0x17C` | cursor | `int32` | V | Cursor index (set by ConfirmWindow_SetCursor); the input handlers' answer. |
| <a id="mouse_cursor"></a>`0x180` | mouse_cursor | `int32` | V | Pending cursor from the mouse (-1 none), set by ConfirmWindow_OnGuiEvent. |
| <a id="option_pending"></a>`0x184` | option_pending | `int32[3]` | V | Per-option dword (+388..+396), cleared by SetDialog; an option whose value is above 0 calls sub_140152494 instead of answering. Writer not found. |
| <a id="confirm_sounds"></a>`0x190` | confirm_sounds | `int32[3]` | V | Confirm sound per option = the row's se_define_3..5 (+0x1C..+0x24). |
| <a id="back_sound"></a>`0x19C` | back_sound | `int32` | V | Back sound = the row's se_define_2 (+0x18). |
| <a id="cursor_sound"></a>`0x1A0` | cursor_sound | `int32` | V | Cursor sound = the row's se_define (+0x14). |
| <a id="close_sound"></a>`0x1A4` | close_sound | `int32` | V | Close sound = the row's se_define_6 (+0x30); default 101 when closing. |
| <a id="guide_bar_state"></a>`0x1A8` | guide_bar_state | `int32` | V | 0 = none, 1 = shown, 2 = hidden by the window; the row byte +0x37 not zero starts it at 1 (set by SetDialog). |
| <a id="option_count"></a>`0x1AC` | option_count | `uint8` | V | Number of options. |
| <a id="back_answers_last"></a>`0x1AD` | back_answers_last | `uint8` | V | Row byte +0x35: back answers the last option instead of 100. |
| <a id="focus_follows_cursor"></a>`0x1AE` | focus_follows_cursor | `uint8` | V | Row byte +0x36 (0 without options): the GUI focus moves with the cursor. |
| <a id="dark_backdrop"></a>`0x1AF` | dark_backdrop | `uint8` | V | Row byte +0x39: a dark backdrop is drawn. |
| <a id="close_sound_on"></a>`0x1B0` | close_sound_on | `uint8` | V | Row byte +0x3A: the close sound plays. |
| <a id="mouse_input"></a>`0x1B1` | mouse_input | `uint8` | V | Row byte +0x3B (set by ConfirmWindow_ApplyCursorFlags): the mouse hover and click events are used. |
| <a id="auto_confirm"></a>`0x1B2` | auto_confirm | `uint8` | V | Auto-confirm flag (set by sub_14029D010 and sub_14029EB08): the window answers with the cursor without input. |
| <a id="clicked"></a>`0x1B3` | clicked | `uint8` | V | Set by a mouse click (ConfirmWindow_OnGuiEvent). |
| <a id="special_mode_a"></a>`0x1BC` | special_mode_a | `uint8` | ? | A special-mode byte read by the input handler; not decoded. |
| <a id="special_mode_b"></a>`0x1BD` | special_mode_b | `uint8` | ? | A special-mode byte read by the input handler; not decoded. |

## Behavior

- V: the answer is the cursor index, 100 for back (or the last option when +429 is set) and 105 for the close of a window with no options.

## Referenced by

- Observed behaviours: [ConfirmWindowRowColumns](../behaviors/ConfirmWindowRowColumns.md)
- Read by: [ConfirmWindow_OnPadInput](../functions/ConfirmWindow_OnPadInput.md)
- Written by: [ConfirmWindow_BindByName](../functions/ConfirmWindow_BindByName.md), [ConfirmWindow_OnGuiEvent](../functions/ConfirmWindow_OnGuiEvent.md), [ConfirmWindow_SetCursor](../functions/ConfirmWindow_SetCursor.md)

## Notes

Names are ours. Several callers set a window from a UIDialog row and copy the row's message text (+0x4) and the option count (the rows' +0x8, +0xC, +0x10 text columns that are non-zero) into their own screen (+1904 = count).

## Open questions

? the writer of the per-option dwords at +388; ? the two special-mode bytes.
