# NxdDataUIMouseCollisionRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_mouse_collision table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="ui_addon"></a>`0x8` | ui_addon | `int32` | V | Read in the code: Sub_1400FE40C uses row+8 (0x1400FE48A) as the key of UITable_GetRow(24) and turns that UIAddon row's path string into the widget key looked up by GUICore_FindWidgetByKey. Observed in the stock rows: 0 to 245, 15 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIMouseCollision](../tables/NxdDataUIMouseCollision.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
