# NxdDataConfigItemVoiceLanguageRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 12 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.config_item_voice_language table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: engine-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="value"></a>`0x4` | value | `int32` | V | Read in the code: The option's stored value: ConfigMenu_ReadSettings compares it with the live setting (cmp [row+4] at 0x14018D366) to find which option is selected. Observed in the stock rows: 0 to 1, 2 distinct values. |
| <a id="name_text"></a>`0x8` | name_text | `int32` | V | Read in the code: Sub_1401B84F0 reads row+8 as the display text id (same code path as TextLanguage). Observed in the stock rows: 3580 to 3581, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataConfigItemVoiceLanguage](../tables/NxdDataConfigItemVoiceLanguage.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
