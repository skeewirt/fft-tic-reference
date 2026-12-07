# EventSprite_CopyToPage

- **Address:** `0x1402732A0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int EventSprite_CopyToPage(void)`
- **Callers:** sub_14023A0B4 (the event scene's per-frame requests: while g_EventSpriteLoadSide is 0 or more)
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the event character block that EventSprite_LoadTask read into the extra sprite page named by g_EventSpriteLoadSide: its sequence offsets become pointers, its frame records, palettes and picture are copied, and the page is marked as holding an event sprite.

## Behavior

- V: the page is g_ExtraPageOwner + 0x7CE8 x side (side = g_EventSpriteLoadSide, the block = g_EventSpriteLoadBuffer); it returns 0 at once when the page's in-use word (+4) is not 0.
- V: the 64 dwords at block +0 are offsets from block +256: each becomes a pointer into the page's copy of the 1,024 sequence bytes (page +0x220), stored in the 64 entries at page +0x20.
- V: the 40 dwords at block +1280 are offsets from block +1440: each becomes two pointers, one into each of two copies of the 480 bytes of frame records (page +0x1328 and +0x1508), stored at page +0x628 and +0xCA8 (8 bytes each; the code names page 0's fields by address, 0x140CE3888 and 0x140CE3F08, plus 0x7CE8 x side).
- V: copies the 512 bytes at block +1920 (16 palettes of 16 colours) to page +0x16E8 and the 25,600 bytes at block +2432 (the 4-bit picture, 256 x 200) to page +0x18E8.
- V: sets the page's in-use word (+4) to 254 and its state word (+8) to 3, and returns 1. It does not write the owner dword (+0).

## Referenced by

- Observed behaviours: [EventSpritesDrawOnAnyUnit](../behaviors/EventSpritesDrawOnAnyUnit.md)
- Reads file formats: [EvtchrBlock](../formats/EvtchrBlock.md)

## Notes

Read whole in IDA (2026-12-06); was sub_1402732A0. Seen live 2026-12-06: called by hand in a battle with a block placed in memory, it returned 1 and the page's words read 254 / 3. Layout of the page: struct ExtraSpritePage; of the block: format EvtchrBlock.

## Open questions

-
