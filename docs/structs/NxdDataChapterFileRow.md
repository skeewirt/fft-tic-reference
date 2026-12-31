# NxdDataChapterFileRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.chapter_file table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="picture"></a>`0x4` | picture | `uint8` | V | Read in the code: 1 makes the full screen picture of this number (event instruction 0x7D) create UIAddonFFTOChapterPicture with the number at +5; 0 does not. It is 1 for the first four pictures of the ending (rows 8 to 11). Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="chapter"></a>`0x5` | chapter | `uint8` | V | Read in the code: the number in the texture name ui/ffto/system/textureparts/c%d_uitx of that picture; 0 loads none. Observed in the stock rows: 0 to 4, 5 distinct values. |

## Referenced by

- Described by tables: [NxdDataChapterFile](../tables/NxdDataChapterFile.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
