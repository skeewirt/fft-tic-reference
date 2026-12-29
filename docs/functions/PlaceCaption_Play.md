# PlaceCaption_Play

- **Address:** `0x14013AFA4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PlaceCaption_Play(void **caption)`
- **Callers:** PlaceCaption_SetOneLine, PlaceCaption_SetTwoLines
- **Callees:** GUIComponent_StopAllStates, GUINode_FindState, GUINode_PlayState, GUIWidget_FindFirstKind1Component2, UIName_Key, UIName_ReleaseKey, sub_1401D1E30

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the time a scene's caption stays, and shows its widget.

## Behavior

- V: every state of the widget's root component is stopped, then its state named caption plays. That state draws nothing: it is a clock, made by PlaceCaption_Bind, and its end hides the caption (PlaceCaption_OnEvent).
- V: the widget is shown last (sub_1401D1E30); one that is up already does not play its Show state again.

## State touched

- Calls: [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1401D1E30](sub_1401D1E30.md)

## Referenced by

- Called by: [PlaceCaption_SetOneLine](PlaceCaption_SetOneLine.md), [PlaceCaption_SetTwoLines](PlaceCaption_SetTwoLines.md)

## Notes

Was sub_14013AFA4.

## Open questions

None recorded.
