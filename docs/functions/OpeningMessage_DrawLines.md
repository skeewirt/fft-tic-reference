# OpeningMessage_DrawLines

- **Address:** `0x14039E43C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void OpeningMessage_DrawLines(void)`
- **Callers:** sub_14039DF20
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draws the revealed part of the current opening message page: two textured quads per line.

## Behavior

- V: for each revealed line it builds two textured quads: the texture row times 16 is the v coordinate, the width comes from the line, the lines sit 20 pixels apart and are centred (x = minus half the width).
- I: the two quads per line are the line's sprite and its reveal edge (rests on the pairing in the body; not followed further).

## State touched

- Reads: [OpeningMessageLine](../structs/OpeningMessageLine.md)

## Notes

Name is ours. No direct calls: everything is inline.

## Open questions

None recorded.
