# NxdDataConfigPadAssignRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_pad_assign table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 4 distinct values. |
| <a id="icon_ids"></a>`0xC` | icon_ids | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Sub_1401925E8 builds the row's icon string: for i = 0..count-1 it formats '<icon=%u>' from the dword at row + dword(+0x0c) + 4*i (0x1401926A7 loads the offset, the loop then reads the elements), count = row+0x10. Observed in the stock rows: 4 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigPadAssign](../tables/NxdDataConfigPadAssign.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
