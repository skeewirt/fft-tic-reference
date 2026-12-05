# ContinuousConfirm_PlacePosition

- **Address:** `0x14014FF7C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_PlacePosition(UIAddonFFTOBattleContinuous *addon, int choice)`
- **Callers:** ContinuousConfirm_OnMoveWait
- **Callees:** GUIState_AddListener, GUINode_PlayStateAtFrameEx

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After the movement: puts the marker at the chosen route's end position.

## Behavior

- V: the continuous_battle_timelines_3 (+0x18) entry of the chosen button is kept at addon +948, registered and played with GUINode_PlayStateAtFrameEx(.., 0, 4); all +0x08 point states are stopped.

## State touched

- Calls: [GUIState_AddListener](GUIState_AddListener.md), [GUINode_PlayStateAtFrameEx](GUINode_PlayStateAtFrameEx.md)

## Referenced by

- Called by: [ContinuousConfirm_OnMoveWait](ContinuousConfirm_OnMoveWait.md)

## Open questions

None recorded.
