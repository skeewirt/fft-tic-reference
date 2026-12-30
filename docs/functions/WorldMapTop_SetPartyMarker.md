# WorldMapTop_SetPartyMarker

- **Address:** `0x14015EC04`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldMapTop_SetPartyMarker(void *addon)`
- **Callers:** None
- **Callees:** PartyMarker_GetTextureRow, UITexturePath_FromRow, GUIWidget_EnsureSlotGroup, UIName_Key, UIName_Assign, UIName_ReleaseKey, MarkerSprite_SetPart

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the walking figure of the world map its picture and stands it still.

## Behavior

- V: a method of the screen worldmap_top_layer.uib (reached through its table at 0x14070F9F8 only). The figure's picture is the part at addon + 2128.
- V: UITexturePath_FromRow turns PartyMarker_GetTextureRow's row into a path; the part gets it when it differs from the one it has.
- V: the marker record at addon + 3480 becomes direction 8 (standing), step 2, and MarkerSprite_SetPart shows it.

## State touched

- Calls: [PartyMarker_GetTextureRow](PartyMarker_GetTextureRow.md), [UITexturePath_FromRow](UITexturePath_FromRow.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md), [UIName_Key](UIName_Key.md), [UIName_Assign](UIName_Assign.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [MarkerSprite_SetPart](MarkerSprite_SetPart.md)

## Notes

Name is ours. This is the figure the enhanced version draws; the dword 0x140D4940C (WorldMap_InitLocations) belongs to the original version's figure.

## Open questions

None recorded.
