# ShopList_GetSortType

- **Address:** `0x14019879C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int ShopList_GetSortType(void *shop, bool buy)`
- **Callers:** ShopList_BuildEntries, sub_14036B5D0
- **Callees:** UITable_GetRowByKeys

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the sort type of the sort line the player chose for the shop's buy or sell list.

## Behavior

- V: the sort state object is read at +112 of the argument; when it is null the function returns that null.
- V: buy (argument non-zero) uses UIMenuSortList set 3 and the chosen line at state +2840; sell uses set 4 and the line at state +2844; a line of -1 counts as 0.
- V: returns the row's sort_type (+0xC) from UITable_GetRowByKeys(43, set, line), or -1 when the row is missing.
- I: the flag is 'mode is not 1' in sub_14036B5D0 (mode 1 = sell), so set 3 holds the buy list's sort lines and set 4 the sell list's.

## State touched

- Calls: [UITable_GetRowByKeys](UITable_GetRowByKeys.md)

## Referenced by

- Called by: [sub_14036B5D0](sub_14036B5D0.md)

## Notes

The result is the sort type the list builders pass to the item list sort (sub_140286228).

## Open questions

None recorded.
