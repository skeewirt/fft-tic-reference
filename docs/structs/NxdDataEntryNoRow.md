# NxdDataEntryNoRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.entry_no table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | ? | Not decoded. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | ? | Not decoded. Observed in the stock rows: empty in every row. |
| <a id="sortie_confirm"></a>`0x8` | sortie_confirm | `int32` | M | Measured over every stock row: Every value is a key of nxd.SortieConfirm. Observed in the stock rows: 0 to 341, 196 distinct values. |
| <a id="gil_bonus_by_mode"></a>`0xC` | gil_bonus_by_mode | `int32[] {int32 offset; uint32 count}` | V | Read in the code: the victory spoils (BattleSpoils_Collect) add element [g_ConfigData+196] (the play mode) of this list in the battle's EntryNo row (key scene variable 50) to the level gil, 100 x the levels of the placed units not on the player side; nothing is added when the list is shorter; a total below 0 becomes 0; the victory page (sub_1402C53F0) pays it. Observed in the stock rows: 41 distinct values. |
| <a id="jp_percent_by_mode"></a>`0x14` | jp_percent_by_mode | `int32[] {int32 offset; uint32 count}` | V | Read in the code: Battle_AwardUnitJp multiplies the acting unit's JP by element [g_ConfigData+196] (the play mode) of this list in the battle's EntryNo row (key scene variable 50); 100 when the list is shorter or the element is 0. Observed in the stock rows: 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataEntryNo](../tables/NxdDataEntryNo.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

? 2 of 5 columns not decoded.
