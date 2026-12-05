# ChronicleCharaList_ResetNodeStates

- **Address:** `0x140176ED8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ChronicleCharaList_ResetNodeStates(UIAddonFFTOBraveStoryWorldSituation *screen)`
- **Callers:** ChronicleCharaList_BuildForPeriod (before the list is rebuilt), sub_140176AFC (when the list is hidden)
- **Callees:** ChronicleCharaList_GetNodeName, UIName_Key, GUINode_FindDescendant, GUINode_StopState, GUINode_FindState, GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts every chart node of the current Chronicle character list back to 'Default'.

## Behavior

- V: needs the chart node (+192); for each pair of the list (count +2648, pairs +2656) the node named by the pair (ChronicleCharaList_GetNodeName) stops 'Select' and plays 'Default'.
- V: it takes the screen object itself, unlike ChronicleCharaList_PlayNodeState, which is called on the interface at screen +48 and so reads the same fields as +144 / +2600 / +2608.

## State touched

- Calls: [ChronicleCharaList_GetNodeName](ChronicleCharaList_GetNodeName.md), [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md)
- Reads: [UIAddonFFTOBraveStoryWorldSituation](../structs/UIAddonFFTOBraveStoryWorldSituation.md)

## Open questions

None recorded.
