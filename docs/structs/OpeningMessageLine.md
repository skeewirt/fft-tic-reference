# OpeningMessageLine

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 4 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One line record of an opening message page.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="texture_row"></a>`0x0` | texture_row | `uint8` | V | Texture row: the quad's v is row x 16. |
| <a id="width"></a>`0x1` | width | `uint8` | V | Line width in pixels; also the reveal length (the line cursor counts up to it). |
| <a id="unused"></a>`0x2` | unused | `uint16` | V | Not read; stock 0. |

## Behavior

- V: read by OpeningMessage_Step and OpeningMessage_DrawLines.

## Referenced by

- Read by: [OpeningMessage_DrawLines](../functions/OpeningMessage_DrawLines.md), [OpeningMessage_Step](../functions/OpeningMessage_Step.md)

## Open questions

None recorded.
