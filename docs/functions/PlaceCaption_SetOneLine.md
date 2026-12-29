# PlaceCaption_SetOneLine

- **Address:** `0x14013AE64`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PlaceCaption_SetOneLine(void **caption, const char *line)`
- **Callers:** EventUnitObject_ApplyId, PlaceCaption_SetTwoLines
- **Callees:** GUITextNode_SetTextExpandedTemp, GUINode_FindState, GUINode_PlayState, PlaceCaption_Play, UIName_Key, UIName_ReleaseKey

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the scene's caption with one line.

## Behavior

- V: `caption` is UIAddonFFTOEventCaption; nothing without its component Caption (+48).
- V: the line goes into the text node Text00 (+56), which is drawn (+144 = 1); the state Line1 plays; then PlaceCaption_Play.
- V: seen live 2026-12-28: one line of plain text at the left of the screen, without the rule the form with two lines has.

## State touched

- Calls: [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [PlaceCaption_Play](PlaceCaption_Play.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md)

## Referenced by

- Called by: [EventUnitObject_ApplyId](EventUnitObject_ApplyId.md), [PlaceCaption_SetTwoLines](PlaceCaption_SetTwoLines.md)

## Notes

Was sub_14013AE64.

## Open questions

None recorded.
