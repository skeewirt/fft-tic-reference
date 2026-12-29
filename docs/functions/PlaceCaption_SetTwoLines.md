# PlaceCaption_SetTwoLines

- **Address:** `0x14013AEE0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PlaceCaption_SetTwoLines(void **caption, const char **line1, const char **line2)`
- **Callers:** EventUnitObject_ApplyId
- **Callees:** GUITextNode_SetTextExpandedTemp, GUINode_PlayState, PlaceCaption_Play, PlaceCaption_SetOneLine

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the caption of an event unit's place label to one or two lines.

## Behavior

- V: when the caption's node (+48 in pointer units, the sixth) exists and line 2 is non-empty: sets line 1 and line 2 on its two text nodes (GUITextNode_SetTextExpandedTemp, both marked dirty), plays 'Line2', then PlaceCaption_Play.
- V: when line 2 is empty it calls PlaceCaption_SetOneLine with line 1 (the one-line form).

## State touched

- Calls: [GUITextNode_SetTextExpandedTemp](GUITextNode_SetTextExpandedTemp.md), [GUINode_PlayState](GUINode_PlayState.md), [PlaceCaption_Play](PlaceCaption_Play.md), [PlaceCaption_SetOneLine](PlaceCaption_SetOneLine.md)

## Referenced by

- Called by: [EventUnitObject_ApplyId](EventUnitObject_ApplyId.md)
- Observed behaviours: [PlaceCaptionTwoLines](../behaviors/PlaceCaptionTwoLines.md)

## Notes

Name is ours.

## Open questions

None recorded.
