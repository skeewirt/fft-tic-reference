# EventPanelRow

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 56 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the EventPanelRows tables: a full screen picture.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="file"></a>`0x0` | file | `pointer` | V | pointer to the file name (rows below 8: without .tex and .clut) |
| <a id="code"></a>`0x8` | code | `uint32` | V | the code handed to the scene callback when a row below 8 has no file name; 21 to 25 and 31 to 35 in the rows |
| <a id="picture_bytes"></a>`0xC` | picture_bytes | `uint32` | V | the size of the file's picture with its palette, which is the last 512 bytes (0x2000, 0x10000 and 0x20000 in the rows) |
| <a id="video_rect"></a>`0x10` | video_rect | `pointer` | V | pointer to four 16-bit numbers x, y, width, height: where the picture goes in the video page (0 from row 8 on) |
| <a id="screen_rect"></a>`0x18` | screen_rect | `pointer` | I | pointer to four 16-bit numbers, 0, 32, 248, 28 for a chapter title (0 from row 8 on) |
| <a id="ptr_c"></a>`0x20` | ptr_c | `pointer` | ? | pointer (0 from row 8 on) |
| <a id="ptr_d"></a>`0x28` | ptr_d | `pointer` | ? | pointer (0 from row 8 on) |
| <a id="kind"></a>`0x30` | kind | `uint32` | V | 0 a chapter title, 1 Game Over, 2 a picture of the ending |
| <a id="title"></a>`0x34` | title | `int32` | I | 0 to 3 the title, chapter less one; -1 in the other rows |

## Referenced by

- Described by tables: [EventPanelRowsDefault](../tables/EventPanelRowsDefault.md), [EventPanelRowsLanguage0](../tables/EventPanelRowsLanguage0.md)

## Open questions

None recorded.
