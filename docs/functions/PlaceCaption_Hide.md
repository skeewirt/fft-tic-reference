# PlaceCaption_Hide

- **Address:** `0x14013B024`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `double PlaceCaption_Hide(void **caption)`
- **Callers:** EventPreview_RunJobChangeScreen, EventScript_Run, sub_1400E43B4, sub_14021EE0C
- **Callees:** GUIComponent_StopAllStates, GUIWidget_FindFirstKind1Component2, sub_1401D1EAC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes a scene's caption away at once.

## Behavior

- V: the root component's states are stopped, both text nodes are no longer drawn (+144 = 0) and the widget is hidden.
- V: called when a scene is over and before the game shows a unit's job change in a scene.

## State touched

- Calls: [GUIComponent_StopAllStates](GUIComponent_StopAllStates.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [sub_1401D1EAC](sub_1401D1EAC.md)

## Referenced by

- Called by: [EventPreview_RunJobChangeScreen](EventPreview_RunJobChangeScreen.md)

## Notes

Was sub_14013B024.

## Open questions

None recorded.
