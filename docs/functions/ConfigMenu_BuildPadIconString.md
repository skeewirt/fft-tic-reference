# ConfigMenu_BuildPadIconString

- **Address:** `0x1401925E8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfigMenu_BuildPadIconString(char *out, int key1, int key2, ...)`
- **Callers:** ConfigMenu_DrawRowValue
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByKeys2, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the icon markup string of a pad button group from a ConfigPadAssign row.

## Behavior

- V: fetches ConfigPadAssign (two-key table) by the keys (a5, a6); the icon ids are the dwords of the array at row + (dword at +0x0C) (0x1401926A7), the count is the dword at +0x10.
- V: for each i below the count appends the markup '<icon=%u>' with the id.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Notes

Name is ours. Column names: ConfigPadAssign +0x0C icon_ids (count at +0x10); +4 is a plain dword, not an array (unread).

## Open questions

None recorded.
