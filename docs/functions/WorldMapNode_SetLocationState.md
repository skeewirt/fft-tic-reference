# WorldMapNode_SetLocationState

- **Address:** `0x14015AE14`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void WorldMapNode_SetLocationState(void *screen, ..., int location, const uint8_t *record16)`
- **Callers:** not recorded
- **Callees:** UITable_GetRowByKey, UserSituation_IsMet, GUINode_PlayShowHide, GUINode_StopState, GUINode_PlayStateAtFrame, GUINode_FindDescendant, GUINode_FindState, GUINode_PlayState, GUIComponent_StopAllStates, sub_14015CC3C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a location's 16-byte state record to its world-map node: shown or hidden, greyed or normal, and the state of three child nodes.

## Behavior

- V: the location index is at most 47; the record is copied to screen +2504 + 16 * index; the function stops when the node pointer of that index (six pointers per index from screen +520) is null.
- V: record byte +8 picks Show or Hide: the other state is stopped and the wanted one is played at its last frame.
- V: when shown: the Town row's user_situation (+0x28) non-zero and not met by UserSituation_IsMet plays the colour state 'Color_Grayout', otherwise 'Color_Default' (GUINode_PlayShowHide with those two names).
- V: it then finds three child nodes by the names sub_14015CC3C(3), (1) and (2) return, stops all their states and plays Show, Hide or Loop on them from record byte +0 (1 or 2) and byte +9, unless the location is one of the three ids at screen +2476..+2484.

## State touched

- Calls: [UITable_GetRowByKey](UITable_GetRowByKey.md), [UserSituation_IsMet](UserSituation_IsMet.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md)

## Referenced by

- Called by: [WorldMap_RefreshLocation](WorldMap_RefreshLocation.md)
- Observed behaviours: [TownRowColumnsWorldMapReads](../behaviors/TownRowColumnsWorldMapReads.md), [WorldMapPlacesAreKeptInFixedArrays](../behaviors/WorldMapPlacesAreKeptInFixedArrays.md)

## Notes

Name is ours (was sub_14015AE14). Reads Town row +0x28 (table 52) and record bytes +0, +8, +9.

## Open questions

? what each of the three child nodes is (their names come from sub_14015CC3C and were not read).
