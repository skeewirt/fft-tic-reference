# TurnRow_Refresh

- **Address:** `0x14010ABE4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char TurnRow_Refresh(void *main, int row, char all)`
- **Callers:** UIAddonFFTOBattleMain4 (its table, slot 4), BattleMain_UpdateFrame, sub_14010BB04
- **Callees:** GUINode_FindState, GUINode_PlayState, GUINode_StopState, GUINode_PlayStateAtFrame, GUITextNode_SetString, GUITextNode_SetTextFormat, GUIComponentGauge_SetValue, FaceNumber_Remap, FaceTexture_FormatName, GUIWidget_EnsureSlotGroup

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws one row of the turn list from its record, for what has changed since the last time (all: everything).

## Behavior

- V: the row's nodes are at main + 520 x row: +21272 the row, +21280 / +21288 / +21296 its three looks (gauge included), +21312 the action's box, +21328 / +21336 / +21344 the three places' numbers, +21352 the action's words, +21360 / +21368 the face.
- V: a record with no face (-1) or a negative unit hides the row.
- V: the look follows +28 (0, 1, else the third) and +32 (not 0: the third).
- V: the place is written as its number + 1; the gauge gets HP against max HP (at least 1); at 0 HP another state of the row plays.
- V: the shown values are kept 4,928 bytes behind the record (row 0's at main + 33360), and only a difference plays a state again.
- V: a new face is drawn with the frame after the change (byte +446 of the record).

## State touched

- Calls: [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_StopState](GUINode_StopState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUITextNode_SetString](GUITextNode_SetString.md), [GUITextNode_SetTextFormat](GUITextNode_SetTextFormat.md), [GUIComponentGauge_SetValue](GUIComponentGauge_SetValue.md), [FaceNumber_Remap](FaceNumber_Remap.md), [FaceTexture_FormatName](FaceTexture_FormatName.md), [GUIWidget_EnsureSlotGroup](GUIWidget_EnsureSlotGroup.md)

## Referenced by

- Called by: [BattleMain_UpdateFrame](BattleMain_UpdateFrame.md)

## Notes

Was sub_14010ABE4.

## Open questions

None recorded.
