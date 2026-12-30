# FacilityTop_BindNodes

- **Address:** `0x1402AC520`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void FacilityTop_BindNodes(UIFFTOFacilityTopBase *top, void *owner, GUINode *root, int row_key, int texture_row)`
- **Callers:** BarTop_Setup, sub_140198998, sub_1401AD180, sub_1401B061C
- **Callees:** sub_1400F70F8, sub_1402A9120, MenuButtonLeft_BindNodes, MainTab_BindNodes, sub_14028F754, GUINode_PlayShowHide, GUINode_FindDescendant, UserSituation_IsMet, GUINode_FindPartByName, UITexturePath_FromRow, GUIWidget_EnsureSlotGroup, UIName_Assign, CharaColorSkin_Resolve, Str_Format, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds a facility top menu to its GUI nodes: the help text, the left menu buttons from a UIMenuButtonLeft row, the tabs and the background picture.

## Behavior

- V: keeps the root (+608) and sub_1400F70F8(root) (+616); binds the text area (+8, sub_1402A9120), the left menu buttons (MenuButtonLeft_BindNodes with row_key) and the tabs (MainTab_BindNodes on +536).
- V: the help text shows button 0's help text id (+464) at once; GUINode_PlayShowHide(root, show 0, instant 1, 'ShowBlur', 'HideBlur').
- V: background ('BG' node): the period index is 0 when user situation 1010 holds, else 1 when 1020 holds, else 2 (situation 1030 is tested but its answer is not used); the picture of UITexturePath row texture_row + index goes into the 'ImageBG' image part (kind 2) after GUIWidget_EnsureSlotGroup registers it; the part is kept at +624.
- V: CharaColorSkin_Resolve(.., 1) gives a colour skin; 'ShowColorChange' / 'HideColorChange' plays on the BG node by whether it is non-zero, and a non-zero skin plays the state 'Ramza%02d_%02d' with (period index + 1, skin + 8).
- I: situations 1010 / 1020 / 1030 are the story-period bands that also choose Ramza's look elsewhere (PartyMarker_GetTextureRow).

## State touched

- Calls: [MenuButtonLeft_BindNodes](MenuButtonLeft_BindNodes.md), [MainTab_BindNodes](MainTab_BindNodes.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [UserSituation_IsMet](UserSituation_IsMet.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [UITexturePath_FromRow](UITexturePath_FromRow.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md), [UIName_Assign](UIName_Assign.md), [CharaColorSkin_Resolve](CharaColorSkin_Resolve.md), [Str_Format](Str_Format.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)
- Writes: [UIFFTOFacilityTopBase](../structs/UIFFTOFacilityTopBase.md)

## Referenced by

- Called by: [BarTop_Setup](BarTop_Setup.md), [PoachersDen_TopSetup](PoachersDen_TopSetup.md)

## Notes

BarTop_Setup passes row_key 3 (errands open) or 7 and texture_row 23.

## Open questions

None recorded.
