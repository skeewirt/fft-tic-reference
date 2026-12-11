# NxdDataConfigPadListRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_pad_list table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="button_ids"></a>`0x4` | button_ids | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Sub_1400B6544 (item 30/31 case): for every element of the array at row + dword(+4), count = row+8, it sets g_ConfigData[0x40 + 4*id] = value, i.e. Observed in the stock rows: 4 distinct values. |
| <a id="config_pad_assign"></a>`0xC` | config_pad_assign | `int32` | V | Read in the code: ConfigMenu_DrawRowValue case 0x1E..0x21 reads ConfigItem +0x28 to get this row, then reads its +0x0c (v241[3]) as the first key for NxdTable_GetRowById/NxdTable_GetEntryCount on ConfigPadAssign (id 270, 0x140190194 lines 793-825). Observed in the stock rows: 1 to 2, 2 distinct values. |
| <a id="unknown10"></a>`0x10` | unknown10 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 1 to 2, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigPadList](../tables/NxdDataConfigPadList.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
