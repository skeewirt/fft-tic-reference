# ResultLabelDrawNode

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The label draw node at result-label task +856: a primitive-type word and a four-byte payload that is either a picture rectangle from the effect label rectangle table or a short text.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="primitive_type"></a>`0xE` | primitive_type | `uint16` | V | Primitive type word of the label. |  |
| <a id="rect_width"></a>`0x10` | rect_width | `uint8` | V | Picture labels: row byte +2 of the language's effect label rectangle table (the label's width in pixels). | [ResultLabel_ShowFixedRects](../functions/ResultLabel_ShowFixedRects.md), [ResultLabel_ShowNext](../functions/ResultLabel_ShowNext.md) |
| <a id="rect_height"></a>`0x11` | rect_height | `uint8` | V | Picture labels: row byte +3 (the height in pixels, 8..10 in stock). | [ResultLabel_ShowFixedRects](../functions/ResultLabel_ShowFixedRects.md), [ResultLabel_ShowNext](../functions/ResultLabel_ShowNext.md) |
| <a id="rect_x"></a>`0x12` | rect_x | `uint8` | V | Picture labels: row byte +0 (the picture's x in a 256 x 256 label picture). | [ResultLabel_ShowFixedRects](../functions/ResultLabel_ShowFixedRects.md), [ResultLabel_ShowNext](../functions/ResultLabel_ShowNext.md) |
| <a id="rect_y"></a>`0x13` | rect_y | `uint8` | V | Picture labels: row byte +1 (the picture's y). | [ResultLabel_ShowFixedRects](../functions/ResultLabel_ShowFixedRects.md), [ResultLabel_ShowNext](../functions/ResultLabel_ShowNext.md) |

## Behavior

- V: text labels store a four-character string in bytes +16..+19 instead, so they are a four-byte union.
- V: all 240 stock rows of the four language tables satisfy x + width <= 256 and y + height <= 256 under this reading and not under the swapped one.

## Notes

Written by ResultLabel_ShowNext, ResultLabel_ShowFixedRects and UnitPanel_FillEffectLine (which copies the row into a four-word rectangle instead of a node).

## Open questions

? the other fields of the node.
