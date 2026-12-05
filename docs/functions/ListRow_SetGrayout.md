# ListRow_SetGrayout

- **Address:** `0x1402A45DC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ListRow_SetGrayout(void *row, int grayed)`
- **Callers:** ShopItemList_FillRow, sub_1402A3B0C
- **Callees:** GUINode_FindState, GUINode_PlayState, GUINode_StopState, UIName_Key, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays a list row's node state 'Grayout' when the flag is set, else 'Default'.

## Behavior

- V: stops the other state first, then plays 'Grayout' (flag set) or 'Default' (flag clear) on the row node.

## State touched

- Calls: [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_StopState](GUINode_StopState.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Open questions

None recorded.
