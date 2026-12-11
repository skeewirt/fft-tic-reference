# NxdDataUIAddonRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 36 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_addon table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="order"></a>`0x4` | order | `int32` | V | Read in the code: Sub_1401D1C6C stores the row word +4 (0x1401D1CAA movzx ecx,word ptr [rax+4]) at widget+0x3E. Observed in the stock rows: -100 to 260, 40 distinct values. |
| <a id="path"></a>`0x8` | path | `string (int32 offset)` | M | Measured over every stock row: File paths. Observed in the stock rows: 124 distinct values, 140 empty. |
| <a id="widget_flag_0"></a>`0xC` | widget_flag_0 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_1"></a>`0xD` | widget_flag_1 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_2"></a>`0xE` | widget_flag_2 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_3"></a>`0xF` | widget_flag_3 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_4"></a>`0x10` | widget_flag_4 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_5"></a>`0x11` | widget_flag_5 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_6"></a>`0x12` | widget_flag_6 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_7"></a>`0x13` | widget_flag_7 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_8"></a>`0x14` | widget_flag_8 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_9"></a>`0x15` | widget_flag_9 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="widget_flag_10"></a>`0x16` | widget_flag_10 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 in every row. |
| <a id="widget_flag_11"></a>`0x17` | widget_flag_11 | `uint8` | V | Read in the code: Sub_1401D1C6C copies the 12 row bytes +0x0c..+0x17 into the low 12 bits of the widget's dword array at +0x58: for byte index i it tests row+0x0c+i (0x1401D1D20 cmp byte ptr [r9],0) and sets/clears bit i of the dword at widget+0x58 (0x1401D1D22/0x1401D1D34). Observed in the stock rows: 0 in every row. |
| <a id="preload"></a>`0x18` | preload | `uint8` | V | Read in the code: Sub_1401D1148 (called once when the add-on manager starts): for every row with byte +0x18 != 0 (0x1401D11B5 cmp [rax+18h],bpl) it passes the row's path string to sub_1400F4E24, pre-loading that layout, and skips paths starting with '#'. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="activates_on_apply"></a>`0x19` | activates_on_apply | `uint8` | V | Read in the code: Turns the add-on on when its row is applied: it gates both the 'blocks the widgets behind' byte and the whole activation step, so a row without it installs the widget but never shows it. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="grouped_activation"></a>`0x1A` | grouped_activation | `uint8` | V | Read in the code: Marks the add-on as a member of a group that is shown together: when set, the add-on is not shown on its own but waits until every add-on whose row also sets this byte is ready, then all of them are shown at once. Observed in the stock rows: 0 in every row. |
| <a id="event_guide"></a>`0x1B` | event_guide | `uint8` | V | Read in the code: UIAddon_LoadByPath copies row byte +0x1b to addon+0x2e (0x1401D1B43/0x1401D1B5F). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="no_skip"></a>`0x1C` | no_skip | `uint8` | V | Read in the code: Zero lets the add-on be marked 'skip' (widget+0x4F): a widget with that byte set is not drawn, is not hit-tested and gets no input. The mark is only applied when the input module's context flag at +0x35A0 is non-zero, and nothing in this image ever writes that flag, so in this build the column changes nothing. (So in the shipped game the byte has no visible effect.). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="pointer_input"></a>`0x1D` | pointer_input | `uint8` | V | Read in the code: Lets the add-on's widget take pointer (mouse) input: on each input event UIAddon_OnEventBase sets the widget's byte +0x4D to (input accepted and this byte non-zero), and GUICore_UpdateFrame hit-tests the pointer only against shown widgets whose byte +0x4D is set. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="blocks_widgets_behind"></a>`0x1E` | blocks_widgets_behind | `uint8` | V | Read in the code: Makes the add-on's widget a barrier: while it is shown the input walk stops at it, so widgets behind it in the widget list get no input events and cannot be hit with the pointer. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="tick_time_source"></a>`0x1F` | tick_time_source | `uint8` | V | Read in the code: Selects which frame delta the widget's animation tick receives: 0 = the slowed delta (frame time x 0.4) and 1 = the game-step delta (frame time x the fast-forward multiplier); any value above 1 stops the widget's tick altogether. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="own_layer"></a>`0x20` | own_layer | `uint8` | V | Read in the code: Draws the add-on's widget root into its own offscreen layer: UIAddon_ApplyRowToWidget copies this byte to the root widget's byte +0x53, and ComponentLayer_Begin forces a layer for the root component when that byte is set (with the renderer's layer feature byte on). Every stock add-on row sets it; only the eight empty rows 8 to 15 hold 0. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIAddon](../tables/NxdDataUIAddon.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
