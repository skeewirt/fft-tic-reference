# EventWindow_LayoutBalloon

- **Address:** `0x1401389C4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventWindow_LayoutBalloon(void *window, int side, int x, int y, int width, int layout, int face, int face_variant, const char *text, int a10, int a11, int tail, int tail_x, int tail_flip, char one_line)`
- **Callers:** sub_1401360D4
- **Callees:** EventWindow_SideRecord, GUICore_IsFocusTarget, GUICore_FocusNode, sub_14013AD2C, UIName_Key, GUINode_FindState, GUINode_PlayState, EventWindow_SizeBalloon, GUINode_SetPosition, GUITextNode_SetTextExpandedTemp, sub_1401397F4, GUINode_FindDescendant, GUINode_FindPartByName, FaceNumber_Remap, FaceTexture_FormatName, GUIWidget_FindFirstKind1Component, GUIComponent_UpdateNodeTree, GUINode_SetScale, GUINode_SetPivot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lays out one dialogue balloon of the event window: hides the other text components, plays the layout states, sizes and places the balloon, sets the text, the face and the tail.

## Behavior

- V: takes the focus off the option nodes of the other records of the side (EventWindow_SideRecord with sizes 0 to 2 except the one used), then plays the states of the balloon component at window + 120 (side 0) or + 648 (side 1), +472: Text01EnFrDe / Text01Ja when the last argument is set, else Text03EnFrDe / Text02Ja; Left / Right / None by the layout argument (0 none, 1 left, 2 right); TextTop or TextBottom by the side.
- V: sizes the balloon root (window + 120 or + 648, +464) through EventWindow_SizeBalloon with the given width and the own height of the root, and places it at (x, y) unless the fixed-position flag of the side (window + 1756 + 20 * side) is set.
- V: sets the text node of the chosen record to the text (argument 9, or an empty string) with GUITextNode_SetTextExpandedTemp; for a face (layout 1 or 2) sets the Eye and Mouth parts of the Face node to the face texture of FaceNumber_Remap(face).
- V: the tail (argument 12: 1 top, 2 bottom, else none) is scaled and placed at the tail x.
- V (seen live 2026-12-09): the balloon root took a height of 264 set by hand, but its frame did not follow: the frames `Normal`, `Round`, `Spike` (references in the balloon component) keep their 210 px, only their width follows the text. A scale of 264 / 210 on the `Round` frame with its position moved down 27 drew a frame one line taller with its top in place; the text components already draw a fourth line, below the 210 px frame.
- V (seen live 2026-12-09): argument 9 is the speaker's name ('Ramza'), not the line; the line reaches the balloon later.

## State touched

- Calls: [EventWindow_SideRecord](EventWindow_SideRecord.md), [GUICore_IsFocusTarget](GUICore_IsFocusTarget.md), [GUICore_FocusNode](GUICore_FocusNode.md), [UIName_Key](UIName_Key.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [EventWindow_SizeBalloon](EventWindow_SizeBalloon.md), [GUINode_SetPosition](GUINode_SetPosition.md), [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [FaceNumber_Remap](FaceNumber_Remap.md), [FaceTexture_FormatName](FaceTexture_FormatName.md), [GUIWidget_FindFirstKind1Component](GUIWidget_FindFirstKind1Component.md), [GUIComponent_UpdateNodeTree](GUIComponent_UpdateNodeTree.md), [GUINode_SetScale](GUINode_SetScale.md), [GUINode_SetPivot](GUINode_SetPivot.md)

## Notes

Was sub_1401389C4.

## Open questions

? arguments 10 and 11 (the second is stored at the side record +520); ? what sub_1401397F4 returns (a text node whose +248 is cleared).
