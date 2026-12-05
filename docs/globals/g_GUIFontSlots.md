# g_GUIFontSlots

- **Kind:** global
- **Address:** `0x143CDA288`
- **Type:** `FontSlot[18]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Per-UIFontType render slots (16 B each): byte +145 'loaded', signed byte at 16*(id+9) = renderer font slot.

## Referenced by

- Described by tables: [GUIFontSlots](../tables/GUIFontSlots.md)
- Read by: [GUIFontRenderer_UploadPalette](../functions/GUIFontRenderer_UploadPalette.md), [GUIFontSlotGroup_OnPartTableLoaded](../functions/GUIFontSlotGroup_OnPartTableLoaded.md), [GUIFontSlotGroup_OnTextureLoaded](../functions/GUIFontSlotGroup_OnTextureLoaded.md), [GUIFontSlotGroup_Poll](../functions/GUIFontSlotGroup_Poll.md), [GUIFontSlotGroup_ReleaseAll](../functions/GUIFontSlotGroup_ReleaseAll.md), [GUIFontSlotGroup_SetImageByName](../functions/GUIFontSlotGroup_SetImageByName.md), [GUIFontSlots_GetTextureRect](../functions/GUIFontSlots_GetTextureRect.md), [GUITextLayout_IconsReady](../functions/GUITextLayout_IconsReady.md), [GUITextNode_Draw](../functions/GUITextNode_Draw.md), [GUITextNode_Layout](../functions/GUITextNode_Layout.md), [GUITextNode_PlaceIcon](../functions/GUITextNode_PlaceIcon.md), [GUITextNode_SetRenderScale](../functions/GUITextNode_SetRenderScale.md), [GUITextNode_UpdateLayout](../functions/GUITextNode_UpdateLayout.md), [GUIWidget_AllResourcesLoaded](../functions/GUIWidget_AllResourcesLoaded.md), [GUIWidget_EnsureSlotGroup](../functions/GUIWidget_EnsureSlotGroup.md), [UIImage_ResolvePart](../functions/UIImage_ResolvePart.md)
- Written by: [GUISystem_CreateSingletons](../functions/GUISystem_CreateSingletons.md)

## Open questions

None recorded.
