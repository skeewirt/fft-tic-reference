# PartyMarker_GetTextureRow

- **Address:** `0x1400FD0E4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `uint32_t PartyMarker_GetTextureRow(void)`
- **Callers:** WorldMapTop_SetPartyMarker, WorldMapBaseList_DrawRow, ContinuousConfirm_SetMarkerTexture
- **Callees:** CharaColorSkin_Resolve, UserSituation_IsMet

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The row of nxd table 143 (UILoadTexturePath) with the party's figure for the world map: always Ramza, by chapter and colour skin.

## Behavior

- V: base 7; CharaColorSkin_Resolve(1) answering 1, 2 or 3 makes it 10, 13 or 16.
- V: + 0 when user situation 1010 is met, + 1 when 1020 is, else + 2 (1030 is asked and its answer dropped).
- V: rows 7, 8, 9 are ramza_a, ramza_b, ramza_c under ui/ffto/worldmap/textureparts; 10 to 18 the same three for the colour skins (ramza_a_09 is row 10, ramza_a_11 row 16).
- V: it reads no save record: who leads the party does not matter.
- V: three callers, so one answer serves the walking figure, the mark in the Locations list and the mark between two battles in a row.

## State touched

- Calls: [CharaColorSkin_Resolve](CharaColorSkin_Resolve.md), [UserSituation_IsMet](UserSituation_IsMet.md)

## Referenced by

- Called by: [ContinuousConfirm_SetMarkerTexture](ContinuousConfirm_SetMarkerTexture.md), [WorldMapBaseList_DrawRow](WorldMapBaseList_DrawRow.md), [WorldMapTop_SetPartyMarker](WorldMapTop_SetPartyMarker.md)

## Notes

Name is ours.

## Open questions

None recorded.
