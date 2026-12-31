# WorldMapLocation_FillIconAndNames

- **Address:** `0x140158CB0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldMapLocation_FillIconAndNames(void *screen, int location, void **nodes)`
- **Callers:** not recorded
- **Callees:** IconBase_FormatPath, PlaceName_GetText, UITable_GetRowByKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a location's icon, name and description nodes from its Town row.

## Behavior

- V: the icon node nodes[0] gets IconBase_FormatPath of the Town picture (+0x1C); the text node nodes[1] gets PlaceName_GetText of the Town place_name (+0x14); the text node nodes[2] gets the Town description string (+4).

## State touched

- Calls: [IconBase_FormatPath](IconBase_FormatPath.md), [PlaceName_GetText](PlaceName_GetText.md), [UITable_GetRowByKey](UITable_GetRowByKey.md)

## Referenced by

- Called by: [Tavern_HasNewEntries](Tavern_HasNewEntries.md)
- Observed behaviours: [TownRowColumnsWorldMapReads](../behaviors/TownRowColumnsWorldMapReads.md)

## Notes

Name is ours (was sub_140158CB0).

## Open questions

None recorded.
