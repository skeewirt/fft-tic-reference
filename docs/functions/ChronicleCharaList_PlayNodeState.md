# ChronicleCharaList_PlayNodeState

- **Address:** `0x1401764B8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ChronicleCharaList_PlayNodeState(void *list_if, void *cell, int selected)`
- **Callers:** vtable 0x14070E6A0 slot 5 (the list interface at screen +48)
- **Callees:** ChronicleCharaList_GetNodeName, UIName_Key, GUINode_FindDescendant, GUINode_StopState, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays 'Select' on the chart node of the selected character of the list and 'Default' on the chart nodes of the others.

## Behavior

- V: slot 5 of the list-callback vtable 0x14070E6A0, which the screen's constructor (sub_14017444C) stores at screen +48 (the address is in the constructor, not here); the function receives that interface, so its +144 / +2600 / +2608 are the screen's chart node (+192), pair count (+2648) and pairs (+2656).
- V: for each pair the node named by the pair (its +0x14 string, read inside ChronicleCharaList_GetNodeName) is found under the chart node; the pair at index `selected` stops 'Default' and plays 'Select', every other pair stops 'Select' and plays 'Default'.
- V: ChronicleCharaList_ResetNodeStates is the companion: it takes the screen itself and puts every node back to 'Default' (before the list is rebuilt and when it is hidden). Both walk the same pairs under the same chart node; the difference is the selected index.
- V: ChronicleCharaList_ZoomChart zooms the chart on the first pair's node; it does not place a cursor.

## State touched

- Calls: [ChronicleCharaList_GetNodeName](ChronicleCharaList_GetNodeName.md), [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)

## Notes

Structure: UIAddonFFTOBraveStoryWorldSituation. I: the second argument is the list cell, which this function does not read.

## Open questions

None recorded.
