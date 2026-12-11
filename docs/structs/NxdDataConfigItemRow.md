# NxdDataConfigItemRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 76 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_item table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="control_kind"></a>`0x4` | control_kind | `int32` | V | Read in the code: Sub_1401B7600 switches on the row dword +4: 1 and 4 -> sub_1401B7E78 (button whose label comes from sub_1401B84F0), 2 -> sub_1401B7CAC with row+0x10 (0x1401B7870) as slider minimum and row+0x14 (0x1401B785A) as maximum, 3 -> sub_1401B7BA8 (switch). Observed in the stock rows: 0 to 5, 6 distinct values. |
| <a id="setting_id"></a>`0x8` | setting_id | `int32` | V | Read in the code: Sub_1400B6498 passes row+8 (0x1400B6527) to sub_1400B6B10 as the word half of a {word id, dword value} pair. Observed in the stock rows: 0 to 331, 9 distinct values. |
| <a id="default_option"></a>`0xC` | default_option | `int32` | V | Read in the code: ConfigMenu_ReadSettings takes row+0x0c as the default option key when the live value is not in the option table (0x14018C8D2/0x14018C8F7), and sub_1400B6498/sub_1400B6B10 read the same dword as the default setting value. Observed in the stock rows: 0 to 100, 17 distinct values. |
| <a id="slider_min"></a>`0x10` | slider_min | `int32` | V | Read in the code: Sub_1401B7600 reads row+0x10 (0x1401B7870) and passes it as a5 to sub_1401B7CAC. Observed in the stock rows: 0 in every row. |
| <a id="slider_max"></a>`0x14` | slider_max | `int32` | V | Read in the code: Sub_1401B7600 reads row+0x14 (0x1401B785A) and passes it as a6 to sub_1401B7CAC, which stores it at slider+660 (the maximum) and clamps to it. Observed in the stock rows: 0 to 100, 3 distinct values. |
| <a id="unknown18"></a>`0x18` | unknown18 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="unknown1c"></a>`0x1C` | unknown1c | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="unknown20"></a>`0x20` | unknown20 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 5 distinct values. |
| <a id="config_pad_list"></a>`0x28` | config_pad_list | `int32` | M | Measured over every stock row: Every value is a key of nxd.ConfigPadList. Observed in the stock rows: 0 to 3, 4 distinct values. |
| <a id="setting_index"></a>`0x2C` | setting_index | `int32` | V | Read in the code: For the volume rows ConfigMenu_ReadSettings reads row+0x2c as an index into the settings array at g_ConfigData+0x80: 0x14018DE52 (movsxd rax,[rax+2Ch]) then *(g_ConfigData + 4*index + 0x80) in the item-46 block, repeating for items 47..52. Observed in the stock rows: 0 to 11, 12 distinct values. |
| <a id="slider_step"></a>`0x30` | slider_step | `int32` | V | Read in the code: ConfigMenu_DrawRowValue, slider branch (row+4 == 2): the new value is current + (row+0x34 or 1) * row+0x30 * delta. Observed in the stock rows: 1 in every row. |
| <a id="slider_step_fast"></a>`0x34` | slider_step_fast | `int32` | V | Read in the code: ConfigMenu_DrawRowValue, slider branch: when the 'fast' argument (a4) is set it uses row+0x34 (0x14019081D, mov r8d,[rax+34h]) instead of 1 as the multiplier of row+0x30. Observed in the stock rows: 1 to 5, 2 distinct values. |
| <a id="name_text"></a>`0x38` | name_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 4021, 45 distinct values. |
| <a id="description_text"></a>`0x3C` | description_text | `int32` | M | Measured over every stock row: Every value is a line of nxd.UI. Observed in the stock rows: 0 to 3643, 13 distinct values. |
| <a id="help_text_2"></a>`0x40` | help_text_2 | `int32` | V | Read in the code: ConfigMenu_SetHelpText: if addon byte +0x34 is non-zero it reads row+0x40 (0x140192BC1, mov r8d,[rdi+40h]) as the text id put into the Text node of the Config/TextArea widget. Observed in the stock rows: 0 to 4022, 35 distinct values. |
| <a id="help_text"></a>`0x44` | help_text | `int32` | V | Read in the code: ConfigMenu_SetHelpText: with addon byte +0x34 == 0 it reads row+0x44 (0x140192BEA) as the text id that sub_140192C38 expands into the help 'Text' node. Observed in the stock rows: 0 to 4022, 40 distinct values. |
| <a id="reset_group"></a>`0x48` | reset_group | `int32` | V | Read in the code: A byte flag read in two places. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigItem](../tables/NxdDataConfigItem.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
