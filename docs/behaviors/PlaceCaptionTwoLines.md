# PlaceCaptionTwoLines

- **Kind:** observed behaviour
- **Scope:** engine (PlaceName table)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [EventUnitObject_ApplyId](../functions/EventUnitObject_ApplyId.md), [PlaceCaption_SetTwoLines](../functions/PlaceCaption_SetTwoLines.md), [PlaceName_GetMapLabel](../functions/PlaceName_GetMapLabel.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A place caption on an event unit can have two lines: the PlaceName's title, and the title of a second PlaceName row named by its place_name column.

## Behavior

- V: EventUnitObject_ApplyId puts line 1 = title (+0xC) and, when place_name (+0x8) is non-zero, line 2 = the title of the row it keys; PlaceCaption_SetTwoLines plays 'Line2' for two lines.
- V: PlaceName_GetMapLabel returns map_label (+0x10) when non-empty, else the title; its only caller is the world-map location node binding; in the stock rows only two places set it.

## Open questions

None recorded.
