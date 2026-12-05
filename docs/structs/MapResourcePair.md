# MapResourcePair

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One file request of a battle map's resource list (exe.map.resource_files): which file to read and how many bytes.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="file_number"></a>`0x0` | file_number | `uint32` | V | First argument of GameData_ReadSectors (the file number of the original disc layout); read from sector 0. |
| <a id="byte_count"></a>`0x4` | byte_count | `uint32` | V | Bytes read; 0 reads nothing. |

## Behavior

- V: MapResource_Read is the only reader (0x140251676, 0x140251683). A request of the map's own resource directory (20 bytes) uses the list only when its dword at +2 is the marker 0xFEEDBACC (0x140251658); its dword at +6 is then the pair index into the current map's list (g_CurrentMapId). Without the marker the request's own +2 / +6 are file and size.
- V: no list end exists in the code: the index comes from the map's directory data, so a list's length is set by the largest index the directory uses (not visible in the executable).
- M: stock lists are runs of valid pairs (file index below 0x4000, size a multiple of 0x800) followed by unrelated data or padding: 2..40 pairs (20 pairs in 54 lists, 40 in 2, ...); language 0 and the other languages have their own 244 distinct lists (none shared between the tables; maps 0 and 22 share one list in each); a map's two lists have the same length and file indexes that differ (language 0 files one lower in the cases read).
- M: pool 0x140685850..0x14068B790 (241 lists packed among other objects) plus three lists of the other-language table before the table (0x1406848B8, 0x140684948, 0x140684B18 = maps 107, 108, 110, 7 pairs each).

## Referenced by

- Read by: [MapResource_Read](../functions/MapResource_Read.md)

## Open questions

? the end of each list (set by the directory data outside the executable).
