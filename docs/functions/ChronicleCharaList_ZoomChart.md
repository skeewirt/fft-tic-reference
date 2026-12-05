# ChronicleCharaList_ZoomChart

- **Address:** `0x140179CB8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ChronicleCharaList_ZoomChart(UIAddonFFTOBraveStoryWorldSituation *screen, bool zoom_in)`
- **Callers:** sub_140173C4C (screen event 5: zoom in when its value is above 0, with guide key 12000 or 12001)
- **Callees:** ChronicleCharaList_GetNodeName, UIName_Key, GUINode_FindPartByName, GUINode_StopState, GUINode_FindState, GUINode_PlayState, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Zooms the Chronicle chart in on the first character of the list, or back out, hiding or showing the rest of the screen.

## Behavior

- V: needs the nodes +232, +192 and +248 and a non-empty list (+2648).
- V: zoom in: the chart part named by the first pair (+2656) gives the target: +11268 / +11272 = the part's position + half its size, +11276 / +11280 = half the size of the node at +248, plus 20 in y; 'ShowUI' stops and 'HideUI' plays on +232; SeDefine key 224.
- V: zoom out: +11268 / +11272 = minus +11232 / +11236; 'HideUI' stops and 'ShowUI' plays; SeDefine key 225.
- V: either way the flag +11264 = zoom_in and +11260 = 0.3 (a float).
- V: the per-frame step sub_140179F60 counts +11260 down by the frame time and, while it runs, scales the nodes +240 and +248 by a factor kept at +11240 (computed by sub_1400FDC48, not read) and places them through sub_14017A154: the pan is clamped to +-500 x +-150 around +11276 / +11280 and kept at +11232 / +11236.

## State touched

- Calls: [ChronicleCharaList_GetNodeName](ChronicleCharaList_GetNodeName.md), [UIName_Key](UIName_Key.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [sub_1400F4BCC](sub_1400F4BCC.md)
- Writes: [UIAddonFFTOBraveStoryWorldSituation](../structs/UIAddonFFTOBraveStoryWorldSituation.md)

## Open questions

? the easing sub_1400FDC48 computes.
