# TownRowColumnsWorldMapReads

- **Kind:** observed behaviour
- **Scope:** engine (world map)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [WorldMapNode_SetLocationState](../functions/WorldMapNode_SetLocationState.md), [WorldMapLocation_FillIconAndNames](../functions/WorldMapLocation_FillIconAndNames.md), [sub_14036E5DC](../functions/sub_14036E5DC.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which columns of a Town (52) row the code reads: +0x14 place_name is the displayed name, +0x28 user_situation greys the map node; +0x0, +0x10, +0x2E and +0x33 are read by none of the 15 readers.

## Behavior

- V: the table is fetched by 16 UITable_GetRowByKey sites in 14 functions and by the registry lookup of sub_14036E5DC; only that function keeps a cache of it.
- V: WorldMapLocation_FillIconAndNames reads picture (+0x1C), place_name (+0x14) and description (+4); WorldMapNode_SetLocationState reads user_situation (+0x28); the location-record builder reads locations_list (+0x24), sort_order (+0x20), has_shop (+0x31) and poachers_den (+0x32).
- V: GameProgress (92) rows are read only at +8 and +0xC (the keys of the WorldMapProgressInfo row); +0, +4 and +0x10 are not read although +0 (0 / 1) and +0x10 (0..340) hold values.

## Open questions

None recorded.
