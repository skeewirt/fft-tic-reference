# NxdDataUIAnnounceRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 28 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_announce table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="kind"></a>`0x8` | kind | `int32` | V | Read in the code: How the announcement is shown: 3 = the banner with its 'Error' state, 10 = the banner with its 'Notification' state, any other value = no banner (only the sound plays). Observed in the stock rows: 0 to 10, 3 distinct values. |
| <a id="link"></a>`0xC` | link | `int32` | V | Read in the code: The sound of the announcement as a typed reference; type 104 = a SeDefine key, played when the announcement is raised (other types: nothing). Observed in the stock rows: 0 to 104, 2 distinct values. |
| <a id="link_2"></a>`0x14` | link_2 | `int32` | V | Read in the code: The announcement's text as a typed reference: type 27 = a UI text line, type 171 = a line of C_Mes_Id_Sample (table 172); any other type leaves the text empty. Observed in the stock rows: 0 to 171, 3 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIAnnounce](../tables/NxdDataUIAnnounce.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
