# EventWindow_BindNodes

- **Address:** `0x1401398F0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventWindow_BindNodes(void *window, void **record, ..., void *layout)`
- **Callers:** UIAddonFFTOEvent_vfunc_4
- **Callees:** UIName_Key, UIName_ReleaseKey, GUINode_FindDescendant, GUINode_FindPartByName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a node record of the event window from its layout by node name: text components, their text nodes, the option nodes, faces and name boards.

## Behavior

- V: looks nodes up by name with UIName_Key and GUINode_FindDescendant / GUINode_FindPartByName (for example `ScrollTextNone`, `ScrollText_EnFrDeNone`, `ScrollTextMiddle`, `Text`, `LayerLeft`, `FaceLeft`, `TextBoardNameLeft`) and stores them in the record.
- V: the option nodes are `ButtonCollision00` and `ButtonCollision01` under the two text components of the record (the Japanese one and the other languages' one); a node is kept only when its kind (+536) is 3.
- V: it numbers them for the window's event handler: node +548 = 100 + i for the Japanese component's option i, 200 + i for the other one (i = 0, 1), and adds the window's id (window +8) to the first free of the node's four owner slots (+584).
- V: the names `ButtonCollision00` / `ButtonCollision01` are used at six sites (two per balloon layout: none, right, left).
- V (seen in the event window layout): the option nodes sit one text line apart in each text component, 54 px in `ScrollText_EnFrDe`, 68 px in `ScrollText` and `ScrollText02_EnFrDe`; no component has a third.

## State touched

- Calls: [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md)

## Referenced by

- Observed behaviours: [StoryChoiceBalloon](../behaviors/StoryChoiceBalloon.md)

## Notes

Was sub_1401398F0. Read for the text components and the option nodes (2026-12-09).

## Open questions

? the record fields past the option nodes (faces, name boards, layers) were not all named.
