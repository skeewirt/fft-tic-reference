# NxdDataUISubTabRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_sub_tab table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ui_text"></a>`0x4` | ui_text | `int32` | V | Read in the code: UI text line of the tab's title, shown in the tab row's 'Text00' text when the tab is selected. Observed in the stock rows: 0 to 3955, 49 distinct values. |
| <a id="help_text"></a>`0x8` | help_text | `int32` | V | Read in the code: The text id of the tab's help line: the Inventory screen (sub_1401AAC74 -> sub_14028F754 -> GUITextNode_SetTextById) shows it under the list while the tab is selected ('View all the shields in your possession.'). Observed in the stock rows: 0 to 1318, 8 distinct values. |
| <a id="icon_part"></a>`0xC` | icon_part | `uint8` | V | Read in the code: (byte) part (frame) index of the tab button's 'Icon' image. |

## Referenced by

- Described by tables: [NxdDataUISubTab](../tables/NxdDataUISubTab.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
