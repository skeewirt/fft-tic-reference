# OpeningCredit_End

- **Address:** `0x1401C1124`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void OpeningCredit_End(void *ui, int key)`
- **Callers:** MovieSubtitles_Step
- **Callees:** GUINode_FindState, GUINode_PlayState, GUINode_StopState, UIName_Key, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ends the opening-credit entry started for a key: stops one state and plays another on each of its nodes.

## Behavior

- V: finds the started entry for the key in the map at node +120 and, per node, stops one state and plays another.

## State touched

- Calls: [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_StopState](GUINode_StopState.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Notes

Read only as far as needed.

## Open questions

None recorded.
