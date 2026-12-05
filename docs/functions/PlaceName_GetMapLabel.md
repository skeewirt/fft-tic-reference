# PlaceName_GetMapLabel

- **Address:** `0x1400FB4DC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `const char *PlaceName_GetMapLabel(unsigned key)`
- **Callers:** WorldMapScreen_BindNodes
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the label a world-map node shows for a place: the long form when the row has one, else the plain name.

## Behavior

- V: looks the key up in the PlaceName table (85; key 0 gives an empty string); returns the string at row +0x10 when it is not empty, else the string at +0xC (the plain name PlaceName_GetText returns).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Observed behaviours: [PlaceCaptionTwoLines](../behaviors/PlaceCaptionTwoLines.md)

## Notes

Name is ours (was sub_1400FB4DC). The only caller passes the Town place_name; the stock rows that set map_label are two places whose names break over lines. The table's cache pointer is g_PlaceNameTable.

## Open questions

None recorded.
