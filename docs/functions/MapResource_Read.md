# MapResource_Read

- **Address:** `0x140251640`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `void MapResource_Read(const void *request, void *dest)`
- **Callers:** MapBlock_LoadTask, MapBlock_LoadStateFile
- **Callees:** GameData_ReadSectors

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads one resource file of the current battle map, using the per-map file list when the request carries the marker id.

## Behavior

- V: does nothing when the request's flag byte (+13) is 0.
- V: when the request's sector field holds the marker value, the sector and size come from pair n of the current map's file list (0x140685050 for language 0, 0x140685450 otherwise); otherwise the request's own sector and size are used.
- V: reads only when the size is not 0 and a destination is given.
- V: the marker is 0xFEEDBACC in the request's dword at +2 (0x140251658); its dword at +6 is then the pair index into the list of the current map (g_CurrentMapId). A pair is {file number, byte count} (MapResourcePair); the code has no list end, the index comes from the map's own directory.

## State touched

- Calls: [GameData_ReadSectors](GameData_ReadSectors.md)
- Reads: [MapResourcePair](../structs/MapResourcePair.md)

## Referenced by

- Called by: [MapBlock_LoadStateFile](MapBlock_LoadStateFile.md), [MapBlock_LoadTask](MapBlock_LoadTask.md)
- Observed behaviours: [MapResourceFilesAreFileNumberAndSizePairsPerMap](../behaviors/MapResourceFilesAreFileNumberAndSizePairsPerMap.md)
- Reads tables: [MapResourceFilesDefault](../tables/MapResourceFilesDefault.md), [MapResourceFilesLanguage0](../tables/MapResourceFilesLanguage0.md)

## Open questions

None recorded.
