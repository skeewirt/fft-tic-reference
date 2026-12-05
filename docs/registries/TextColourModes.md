# TextColourModes

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [GUITextNode_Draw](../functions/GUITextNode_Draw.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The colour modes of a text node's four colours (fill, outline, glow, shadow) as GUITextNode_Draw combines them through UIColor_CombineSlot.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="drawtimesnode"></a>0 | `DrawTimesNode` |  | V | The draw colour times the node colour; the font row's colour is ignored. |
| <a id="fontrowcolour"></a>1 | `FontRowColour` |  | V | The font row's colour. |
| <a id="drawnodeandrow"></a>2 | `DrawNodeAndRow` |  | V | The draw colour times the node colour times the font row's colour. |

## Behavior

- V: any other mode gives white.
- V: the node holds (colour, mode) for the fill (+280, +264), the outline (+284, +268), the glow (+288, +272) and the shadow (+292, +276).

## Open questions

None recorded.
