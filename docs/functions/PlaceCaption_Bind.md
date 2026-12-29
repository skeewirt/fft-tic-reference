# PlaceCaption_Bind

- **Address:** `0x14013B07C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long PlaceCaption_Bind(void **caption)`
- **Callers:** the addon's set-up (through the table)
- **Callees:** GUINode_FindDescendant, GUINode_FindPartByName, GUINode_FindState, GUIWidget_FindFirstKind1Component2, UIName_Key, UIName_ReleaseKey, sub_140409684

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the parts of the scene's caption in its layout and makes the clock that hides it.

## Behavior

- V: a function of UIAddonFFTOEventCaption's table (0x140711118); no direct call.
- V: +48 = the component Caption, +56 and +64 = its text nodes Text00 and Text01.
- V: a new state named caption is added to the root component; its last frame (+88) is 300 less the last frame of the state Hide, so a caption is gone 300 frames after it came.

## State touched

- Calls: [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindState](GUINode_FindState.md), [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Notes

Was sub_14013B07C.

## Open questions

None recorded.
