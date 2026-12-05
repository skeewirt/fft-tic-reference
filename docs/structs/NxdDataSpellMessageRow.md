# NxdDataSpellMessageRow

- **Kind:** structure
- **Area:** [Data access](../areas/data.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.spell_message table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="ability"></a>`0x4` | ability | `int32` | V | Read in the code: The ability id the line belongs to: the spell line of a voice pattern is the row of that pattern's set whose value equals the ability being used. Observed in the stock rows: 1 to 350, 167 distinct values. |
| <a id="scion_labels"></a>`0x8` | scion_labels | `int32` | M | Measured over every stock row: Every value is a key of nxd.ScionLabels. Observed in the stock rows: 340325 to 355591, 1181 distinct values. |

## Referenced by

- Described by tables: [NxdDataSpellMessage](../tables/NxdDataSpellMessage.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
