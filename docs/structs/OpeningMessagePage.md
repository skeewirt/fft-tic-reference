# OpeningMessagePage

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One page of the opening's message text: a header and line_count 4-byte line records. Records are 8-aligned (a zero dword pads an odd size). Stock: 48 records of 1..6 lines.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="line_count"></a>`0x0` | line_count | `uint8` | V | Lines on the page. Not bounds-checked: line i writes word 0x1418775A0 + 2i and 0x1418775AE + 2i, so an eighth line would reach the reveal counter word_1418775BC (I: 7 is the most; stock 1..6). |
| <a id="texture_page"></a>`0x1` | texture_page | `uint8` | V | Bits 0..3: texture page x (x = n << 6); bit 4: texture page y 256. |
| <a id="kind"></a>`0x2` | kind | `uint8` | V | High nibble 0x10: before the page the opening background image (low nibble + 2) is loaded through sub_140380020 (file 878) and the reveal map cleared; 0x20: wait for the loader, then run the column reveal effect; 0x00: a plain page. |
| <a id="unused"></a>`0x3` | unused | `uint8` | V | Not read (only bytes 0..2 are taken from the header); stock 0. |
| <a id="lines"></a>`0x4` | lines | `OpeningMessageLine[line_count]` | V | Line records. |

## Behavior

- V: OpeningMessage_Step reads it; OpeningMessage_DrawLines draws it.

## Referenced by

- Read by: [OpeningMessage_Step](../functions/OpeningMessage_Step.md)

## Notes

Pool 0x140699440..0x14069972C. Reached by exe.ui.opening_sprite_lists ids 0..47 (four sets of 12: 0x1407BEF20 language 0, 0x1407BEF80 language 2, 0x1407BEFE0 language 3, 0x1407BF040 other). Opening_LoadMessageSprites stores the set pointer in qword_1418775C0 and the page range dword_141877594 = 0x000C0000.

## Open questions

None recorded.
