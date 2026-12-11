# MapText_SetPlaceName

- **Address:** `0x140102BDC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MapText_SetPlaceName(Window *win, int mapId)`
- **Callers:** not followed
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, PlaceName_GetText, GUITextNode_SetString

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets a window's text node to the place name of a map.

## Behavior

- V: fetches the Map row (table 60; Find at 0x140102C14, GetRowById 0x140102C2A, GetRow 0x140102C54); reads row +8 (place_name) at 0x140102C65, resolves it through PlaceName_GetText and sets the window's text node.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [PlaceName_GetText](PlaceName_GetText.md), [GUITextNode_SetString](GUITextNode_SetString.md)

## Notes

Name is ours.

## Open questions

None recorded.
