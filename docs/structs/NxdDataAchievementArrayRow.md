# NxdDataAchievementArrayRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.achievement_groups table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 6 distinct values. |
| <a id="list_entries"></a>`0xC` | list_entries | `struct[] {int32 offset; uint32 count}` | V | Read in the code: Array of 8-byte entries (u16 list key at element +0, i32 value at element +4); the game searches it for the caller's (list key, value) pair and returns the element's index, which is then used to address the per-list mark byte arrays of the achievement manager. Observed in the stock rows: 7 distinct values. |
| <a id="unknown14"></a>`0x14` | unknown14 | `int32[] {int32 offset; uint32 count}` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataAchievementArray](../tables/NxdDataAchievementArray.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
