# NxdDataUIModalRow

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 24 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the nxd.ui_modal table (data table). The key is not stored in the row: it is in the file's entry index. Verdict: designer-data.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown00"></a>`0x0` | unknown00 | `int32` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: 0 in every row. |
| <a id="unknown04"></a>`0x4` | unknown04 | `string (int32 offset)` | V | Read in the code: No code of the game reads this column. Observed in the stock rows: empty in every row. |
| <a id="priority"></a>`0x8` | priority | `int32` | V | Read in the code: Priority of the modal row: UIModal_BuildRecords sorts the records by this value, highest first, and UIModal_FindActiveRow takes the first record (in that order) whose owner window is showing as the active modal. Observed in the stock rows: 100 to 300, 9 distinct values. |
| <a id="ui_addons"></a>`0xC` | ui_addons | `int32[] {int32 offset; uint32 count}` | V | Read in the code: The add-ons (UIAddon row ids, up to four) whose input is cut while this modal row is the active one: UIAddon_OnEventBase finds its own id in the active record's list and then neither marks its widget for pointer input nor runs its input handler. Add-ons not listed keep working. Observed in the stock rows: 6 distinct values. |
| <a id="unknown14"></a>`0x14` | unknown14 | `int32` | V | Read in the code: When set, the row's owner window lends its name to its widget while the row is active: UIModal_FindActiveRow assigns the owner node's name (node +280) to the widget's second name key (widget +32) and clears it again when another row becomes active. What reads that key is not established. Observed in the stock rows: 0 to 1, 2 distinct values. |

## Referenced by

- Described by tables: [NxdDataUIModal](../tables/NxdDataUIModal.md)

## Notes

Offsets are bytes from the row start; strings are stored as offsets into the file string pool, arrays as an offset and a count. Our names; roles of columns not traced to a reader are inferred (I) or open (?).

## Open questions

None recorded.
