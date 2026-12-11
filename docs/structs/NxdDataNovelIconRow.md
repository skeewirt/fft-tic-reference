# NxdDataNovelIconRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 20 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.novel_icon table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="icon"></a>`0x8` | icon | `int32` | V | Read in the code: Icon id handed to GuiImage_SetIconById for the two novel-page image nodes. Observed in the stock rows: 0 to 430, 101 distinct values. |
| <a id="pin_position"></a>`0xC` | pin_position | `int32` | V | Read in the code: 0..2 selector for which pin position state the page plays: 0 = PinPNone, 1 = PinPRight, 2 = PinPCenter, and 0/1 (the first two codes) also switch the blur state on. Observed in the stock rows: 0 to 2, 3 distinct values. |
| <a id="opaque_background"></a>`0x10` | opaque_background | `int32` | V | Read in the code: 1 selects the 'OpaqueBG' state of the novel page; any other value selects 'TranslucentBG'. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataNovelIcon](../tables/NxdDataNovelIcon.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
