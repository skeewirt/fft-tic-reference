# WorldMap_InitLocations

- **Address:** `0x14033EC0C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void WorldMap_InitLocations(void)`
- **Callers:** ClassicMenu_RunScreenStack (the world and town loop)
- **Callees:** PackedBlock766_Load, EventVar_Read, EventVar_Write, sub_140340FD0, sub_140340B94, sub_1403413C4, sub_140341094, WorldMenu_AllocOverlayRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets up the world-map screen: the sprite piece list, the location markers and the road markers.

## Behavior

- V: converts 13 groups of 17 piece templates (0x1407BAC78, 24 bytes each) into the live sprite piece list.
- V: for each of 48 locations (index 47 skipped) builds a 52-byte marker record from the location offset table (0x1406933A0, 8 bytes each); the first 43 become active markers.
- V: reads event variables 556 + n for the 51 roads and event variables 84, 49, 46 and 47 for the screen state.
- V: calls the packed block loader with a block index and several set-up helpers (a per-location helper in the marker loop and four more after it).
- V: the 13 x 17 piece records are read with a pointer that starts at 0x1407BAC78 (8 bytes into the first 24-byte record, which starts at 0x1407BAC70) and moves 24 bytes a piece and 0x198 a set; each record is read at pointer -8 .. +0xC: +0 and +4 are two flag sources, +8 is the sheet u, +12 the sheet v (low byte only), +16 the width (0 = an empty piece: flag word 0x200 and nothing else written) and +20 the height.
- V: the piece's flag word takes bits 6..9 of record +0 as its low nibble (bit 7 set) and bit 8 of record +4 as bit 0x10; the packed texture word is v | u << 8 | width << 16 | height << 24 (low bytes); the running x and y start at -256 / -192 and advance by the width and, after each set, the height.
- V: the location loop runs 0..47 over LocationMarkerOffsets: rows 43..46 are visited but skipped, row 47 is skipped explicitly, so only rows 0..42 are read; row byte +2 is stored at marker record +0, byte +3 at +4, the word +0 at +8 and the word +4 at +10 (bytes +6 and +7 are never read).
- V: 2 minus the row byte +2 goes to Town_IsMarked at two sites and the marker record's page / sprite id at +0x10 is 107 minus (that value is non-zero): the byte is a 3-state location class, not a mark; the byte at row +3 is not read again.
- V: the road loop reads event variable 556 + i for i = 0..50 and calls WorldMapRoute_Refresh: variable 556 + the road id opens a road.
- V: the table walk reads the template block through its own address only; no other function reads SpritePieceTemplates.
- V: second half: when event variable 84 is not 0, that many days pass (sub_14039DA58) and it is set to 0. WorldMapScreen_SetProgress gets event variable 49 and situation counter 0, the date comes from variables 46 and 47; then WorldMap_ApplyProgressInfo runs, then every place and every road.
- V: the figure of the party is a fixed picture, not a member of the party: the dword 0x140D4940C becomes 2 when event variable 105 is 1, 3 when it is 2, and 0 otherwise.
- V (corrects the line above): that dword is the picture of the original version's figure (+20 of the record at 0x140D493F8); the enhanced version's comes from PartyMarker_GetTextureRow.

## State touched

- Calls: [PackedBlock766_Load](PackedBlock766_Load.md), [EventVar_Read](EventVar_Read.md), [EventVar_Write](EventVar_Write.md), [WorldMenu_AllocOverlayRecord](WorldMenu_AllocOverlayRecord.md)

## Referenced by

- Called by: [ClassicMenu_RunScreenStack](ClassicMenu_RunScreenStack.md)
- Observed behaviours: [WorldMapEventPutOff](../behaviors/WorldMapEventPutOff.md), [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)
- Reads tables: [LocationMarkerOffsets](../tables/LocationMarkerOffsets.md), [SpritePieceTemplates](../tables/SpritePieceTemplates.md)

## Notes

The first half (piece, marker and road set-up) was read closely; of the second half only what the last bullet says.

## Open questions

?: the rest of the second half of the function.
