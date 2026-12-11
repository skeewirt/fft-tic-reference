# LandscapeLabel_Show

- **Address:** `0x140107F14`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void LandscapeLabel_Show(void *node, int row)`
- **Callers:** sub_1400E4924
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, GUINode_FindState, GUINode_PlayState, GUITextNode_SetString, sub_1400F5828

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the text of a LandscapeHeight row on a text node and plays its state.

## Behavior

- V: fetches the LandscapeHeight row (nxd 287) of the argument and sets the node's text to the string at the dword offset +4 of the row (column text); the row's +0 is not read.
- I: the string is a landscape or place label.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUITextNode_SetString](GUITextNode_SetString.md)

## Notes

Name is ours. Reads LandscapeHeight +4.

## Open questions

None recorded.
