# ResultLabel_ShowFixedRects

- **Address:** `0x140268350`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ResultLabel_ShowFixedRects(...)`
- **Callers:** ResultLabel_AnimateScale, sub_140206344, sub_14026880C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts two fixed result labels whose rectangles are rows 52 and 53 of the effect label rectangle table of the text language.

## Behavior

- V: picks one of the four label rectangle tables by the text language (g_LanguageInfo +8: 0, 1, 2, 3) and reads row 52 (bytes 208..211) and row 53 (bytes 212..215).
- V: each row becomes the four-byte payload of a label draw node (see ResultLabelDrawNode): the row's bytes are written to node +18 (x), +19 (y), +16 (width) and +17 (height).

## State touched

- Writes: [ResultLabelDrawNode.rect_x](../structs/ResultLabelDrawNode.md#rect_x), [ResultLabelDrawNode.rect_y](../structs/ResultLabelDrawNode.md#rect_y), [ResultLabelDrawNode.rect_width](../structs/ResultLabelDrawNode.md#rect_width), [ResultLabelDrawNode.rect_height](../structs/ResultLabelDrawNode.md#rect_height)

## Notes

Only the table reads were followed.

## Open questions

? which labels rows 52 and 53 are.
