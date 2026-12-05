# NxdDataUIChronicleCharaListRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_chronicle_chara_list table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="lore_dictionary"></a>`0x8` | lore_dictionary | `int32` | V | Read in the code: First key of the LoreDictionary (Persons) entry of the character this list row stands for; the chronicle's character list takes the name, full name, face, sprite shape, palette, affiliation and clear mark from that entry. Observed in the stock rows: 0 to 4600, 35 distinct values. |
| <a id="image_part"></a>`0xC` | image_part | `int32` | V | Read in the code: Part (frame) index shown by the list cell's 'ImageIcon' image node; 0 = leave the node's own frame. Observed in the stock rows: 0 to 61, 57 distinct values. |
| <a id="lore_dictionary_2"></a>`0x10` | lore_dictionary_2 | `int32` | V | Read in the code: Second key of that LoreDictionary entry (the entry variant of the character for this period). Observed in the stock rows: 0 to 50, 8 distinct values. |
| <a id="node_name"></a>`0x14` | node_name | `string (int32 offset)` | V | Read in the code: Name of the GUI node on the period's character chart where this character is placed and highlighted. Observed in the stock rows: 11 distinct values, 1 empty. |

## Referenced by

- Described by tables: [NxdDataUIChronicleCharaList](../tables/NxdDataUIChronicleCharaList.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
