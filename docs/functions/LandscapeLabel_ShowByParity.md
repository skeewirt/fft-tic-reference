# LandscapeLabel_ShowByParity

- **Address:** `0x140108038`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void LandscapeLabel_ShowByParity(void *node, int row)`
- **Callers:** sub_1400E4974
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, GUINode_FindState, GUINode_PlayState, GUINode_PlayStateAtFrame, GUINode_StopState, GUITextNode_SetString, sub_1400F5828

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The two-state variant of LandscapeLabel_Show: the node state depends on the row number.

## Behavior

- V: row number plus 66 selects the LandscapeHeight row; its string at +4 is set on the text node; a row number of 20 or more uses the states at +58088 / +58120, a lower one the states at +58072 / +58104 (chosen by the parity of the number).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_StopState](GUINode_StopState.md), [GUITextNode_SetString](GUITextNode_SetString.md)

## Notes

Name is ours. Reads LandscapeHeight +4.

## Open questions

None recorded.
