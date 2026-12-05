# NxdDataUIDialogRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 60 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_dialog table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_text"></a>`0x4` | ui_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 3983, 73 distinct values. |
| <a id="option_1_text"></a>`0x8` | option_1_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 3911, 23 distinct values. |
| <a id="option_2_text"></a>`0xC` | option_2_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 3893, 22 distinct values. |
| <a id="option_3_text"></a>`0x10` | option_3_text | `int32` | V | Read in the code: UI text line of the third option button (0 = the dialog has at most two options); it also counts as an option for the button layout. Observed in the stock rows: 0 to 70, 2 distinct values. |
| <a id="se_define"></a>`0x14` | se_define | `int32` | V | Read in the code: SeDefine sound played when the cursor moves to another option. Observed in the stock rows: 0 to 17, 2 distinct values. |
| <a id="se_define_2"></a>`0x18` | se_define_2 | `int32` | V | Read in the code: SeDefine sound played when the dialog is answered with the back button. Observed in the stock rows: 0 to 104, 5 distinct values. |
| <a id="se_define_3"></a>`0x1C` | se_define_3 | `int32` | V | Read in the code: SeDefine sound played when option 1 is confirmed. Observed in the stock rows: 0 to 261, 13 distinct values. |
| <a id="se_define_4"></a>`0x20` | se_define_4 | `int32` | V | Read in the code: SeDefine sound played when option 2 is confirmed. Observed in the stock rows: 0 to 15, 3 distinct values. |
| <a id="se_define_5"></a>`0x24` | se_define_5 | `int32` | V | Read in the code: SeDefine sound played when option 3 is confirmed. Observed in the stock rows: 0 to 15, 2 distinct values. |
| <a id="ui_button_guide"></a>`0x28` | ui_button_guide | `int32` | V | Read in the code: First key of the UIButtonGuide row shown as the guide bar of a dialog that has no option buttons (0 = row 53). Observed in the stock rows: 0 to 21008, 4 distinct values. |
| <a id="ui_button_guide_2"></a>`0x2C` | ui_button_guide_2 | `int32` | V | Read in the code: Second key of that UIButtonGuide row (the sub-row of the guide set). Observed in the stock rows: 0 in every row. |
| <a id="se_define_6"></a>`0x30` | se_define_6 | `int32` | V | Read in the code: SeDefine sound played when an option-less dialog is closed (0 = sound 101); played only when byte +0x3A is set. Observed in the stock rows: 0 to 104, 3 distinct values. |
| <a id="default_option"></a>`0x34` | default_option | `int8` | V | Read in the code: (byte +0x34, signed) the option the cursor starts on; -1 = none. |
| <a id="back_selects_last"></a>`0x35` | back_selects_last | `uint8` | V | Read in the code: When set, the back button answers the dialog with its last option (option count - 1); when 0 it answers 100 (cancelled). |
| <a id="cursor_focus"></a>`0x36` | cursor_focus | `uint8` | V | Read in the code: When set, the GUI focus (finger cursor) moves onto the option button the cursor is on; 0 clears the focus (always 0 for a dialog without options). |
| <a id="hides_guide_bar"></a>`0x37` | hides_guide_bar | `uint8` | V | Read in the code: When set, the screen's own button guide bar is hidden while the dialog shows and shown again when it closes. |
| <a id="no_button_guide"></a>`0x38` | no_button_guide | `uint8` | V | Read in the code: (byte +0x38) 1 = a dialog without options shows no guide bar; 0 = it shows the UIButtonGuide row of +0x28 / +0x2C. |
| <a id="dims_background"></a>`0x39` | dims_background | `uint8` | V | Read in the code: When set, the dialog plays 'ShowBlack' / 'HideBlack' on its root: a dark backdrop behind it while it shows. |
| <a id="close_sound_on"></a>`0x3A` | close_sound_on | `uint8` | V | Read in the code: When set, closing a dialog without options plays its close sound (se_define_6). |
| <a id="mouse_input"></a>`0x3B` | mouse_input | `uint8` | V | Read in the code: When set, the option buttons take the mouse: hover moves the cursor, a click picks the option; an option-less dialog also closes on input action 22. |

## Referenced by

- Described by tables: [NxdDataUIDialog](../tables/NxdDataUIDialog.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
