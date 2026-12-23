# WorldMapScreen_IsLocationChanging

- **Address:** `0x14015BD84`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool WorldMapScreen_IsLocationChanging(void *screen, void *action)`
- **Callers:** sub_14015845C
- **Callees:** UIName_Key, GUINode_FindState, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether a place without a picture of its own is still appearing or vanishing.

## Behavior

- V: action +4 = the place (47 at most), +9 must be 0. True while the state Show or Hide of the place's node plays (byte +105 of the state).
- V: the map waits for it when a place with a picture would wait for its opening layout (wm_base_<number>.uib).

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindState](GUINode_FindState.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Open questions

None recorded.
