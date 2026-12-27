# WorldMapNode_SetLocationState

- **Address:** `0x14015AE14`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldMapNode_SetLocationState(void *screen, ..., int location, const uint8_t *record16)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, UserSituation_IsMet, GUINode_PlayShowHide, GUINode_StopState, GUINode_PlayStateAtFrame, GUINode_FindDescendant, GUINode_FindState, GUINode_PlayState, GUIComponent_StopAllStates, WorldMapNode_GetMarkName

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a location's 16-byte state record to its world-map node: shown or hidden, greyed or normal, and the state of three child nodes.

## Behavior

- V: the location index is at most 47; the record is copied to screen +2504 + 16 * index; the function stops when the node pointer of that index (six pointers per index from screen +520) is null.
- V: record byte +8 picks Show or Hide: the other state is stopped and the wanted one is played at its last frame.
- V: when shown: the Town row's user_situation (+0x28) non-zero and not met by UserSituation_IsMet plays the colour state 'Color_Grayout', otherwise 'Color_Default' (GUINode_PlayShowHide with those two names).
- V: it then finds three child nodes by the names WorldMapNode_GetMarkName gives: 'Quest' (mark 1), 'MidwayPoint' (2) and 'Next' (3), stops all their states, plays Show on the node of the mark in record byte +0 (then Loop when byte +9 is set) and Hide on the others.
- V: the mark is taken as 0 for a place that is not on the map (byte +8) and for one of the three ids at screen +2476..+2484, so such a place is drawn without its mark.
- V: the 'Color_Grayout' state of a place tints its picture (#9B9B9B in the map layout); the marks are not tinted.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [UserSituation_IsMet](UserSituation_IsMet.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [WorldMapNode_GetMarkName](WorldMapNode_GetMarkName.md)

## Referenced by

- Called by: [WorldMap_RefreshLocation](WorldMap_RefreshLocation.md)
- Observed behaviours: [TownRowColumnsWorldMapReads](../behaviors/TownRowColumnsWorldMapReads.md), [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)

## Notes

Name is ours (was sub_14015AE14). Reads Town row +0x28 (table 52) and record bytes +0, +8, +9.

## Open questions

None recorded.
