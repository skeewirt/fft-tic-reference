# NxdDataConfigItemScreenModeRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_item_screen_mode table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="value"></a>`0x4` | value | `int32` | V | Read in the code: ConfigMenu_ReadSettings compares row+4 with g_ConfigData byte +0x11 (0x14018C817) to pick the current index. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="unknown08"></a>`0x8` | unknown08 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 3502 to 3504, 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigItemScreenMode](../tables/NxdDataConfigItemScreenMode.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
