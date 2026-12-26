# UnitTag_LightOn

- **Address:** `0x1401EAAF8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitTag_LightOn(void *unused, void *sceneUnit, int duration)`
- **Callers:** sub_1401EAE04 (4 sites)
- **Callees:** ClutFade_SetTarget, GUINode_StopState, GUINode_PlayStateAtFrameEx

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Lights a unit on the field and its tag: the unit's colours fade and the tag plays its lit state.

## Behavior

- V: calls ClutFade_SetTarget for the unit's own row of bank 3 with mode 11 (there and back, over and over), the given duration and 8, 8, 8 for the three colours.
- V: for a unit with a battle record whose slot is not 0xFF, the component of its tag (the battle's main window, +0x118 + 1,000 x slot) stops the state kept at +0xE538 and plays the one at +0xE528.

## State touched

- Calls: [ClutFade_SetTarget](ClutFade_SetTarget.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrameEx](GUINode_PlayStateAtFrameEx.md)

## Notes

Source: exe code read 2026-12-26. 182 bytes, read whole.

## Open questions

None recorded.
