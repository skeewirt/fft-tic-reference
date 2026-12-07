# EvtchrBlock

- **Kind:** file format
- **Area:** [Event system](../areas/event-system.md)
- **Read by:** [EventSprite_LoadTask](../functions/EventSprite_LoadTask.md), [EventSprite_CopyToPage](../functions/EventSprite_CopyToPage.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One event character sprite: a pose library of one character (or a prop set) for story scenes, with its own sequences, frame records, 16 palettes and a 4-bit picture. The file fftpack/event_evtchr_bin.bin holds 143 blocks of 30,720 bytes (15 sectors each, data kind 44); EventSprite_LoadTask reads block n from sector 15 n and EventSprite_CopyToPage copies it into an extra sprite page.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="sequence_offsets"></a>+0 | sequence_offsets | `u32[64]` | V | Offsets from +256 of the 64 sequences; sequence k of page 0 / 1 is played as sequence 500 + k / 600 + k. |
| <a id="sequences"></a>+256 | sequences | `u8[1024]` | V | Sequence commands in the battle sprite sequence format: a frame byte (0xD2 + frame number) and a wait, 0xFF-prefixed commands; the stock blocks mostly show one frame for 2 ticks and end with 0xFF 0xFF. |
| <a id="frame_offsets"></a>+1280 | frame_offsets | `u32[40]` | V | Offsets from +1440 of the 40 frame records; frame f is drawn as frame number 0xD2 + f. |
| <a id="frames"></a>+1440 | frames | `u8[480]` | V | Frame records in the battle sprite frame format (byte 0 = pieces - 1 \| angle index << 3, byte 1 flags, 4 bytes a piece). |
| <a id="palettes"></a>+1920 | palettes | `u16[16][16]` | V | 16 palettes of 16 colours (15-bit, red in the low bits); opcode 0x7F gives a unit one of them (EventSprite_ApplyPalette). |
| <a id="picture"></a>+2432 | picture | `u4[200][256]` | V | The 4-bit picture, 128 bytes a row, 200 rows; the page copy takes exactly these 25,600 bytes. |
| <a id="tail"></a>+28032 | tail | `u8[2688]` | V | 21 more rows of picture size; not copied by EventSprite_CopyToPage. Non-zero in 136 of the 143 blocks. |

## Behavior

- V (game data, 2026-12-06): 114 of the 143 blocks use one layout: frames 0..34 are one 32 x 40 piece each (size code 11, placed at x -17, y -35 from the ground point) on a grid of 7 a row and 5 rows; frames 35..39 continue the grid at row 200, below the picture. The other 29 blocks carry frame records of their own.
- V (game data): block 16 has no HD picture (EventSpriteHdTextures reads -1) and its frame offsets past frame 16 point outside the frame records; no stock event script loads it.
- V (code read): for the blocks 35, 61, 96, 112 and 135 EventSprite_LoadTask replaces the 28,288 bytes from +2432 (picture and tail, 221 rows) with the file fftpack/spr/evtchr/evtchr_<n>.tex.
- V (game data, 2026-12-07): the HD picture of block n (g2d entry EventSpriteHdTextures[n]) is 113,152 bytes: 512 x 442 pixels, 4 bits each, two a byte with the left pixel in the low nibble; rows 0..399 are the 256 x 200 picture at twice the size, in the same frame layout; rows 400..441 are filler (0, 15 or a few other values).
- V (game data, 2026-12-07): the second entry EventSprite_LoadTask names (EventSpriteHdTextures[n] + 140) is all 0 for 136 of the 143 blocks; for blocks 41, 66, 80, 85, 88, 123 and 135 it holds data (113,152 or 226,304 bytes).
- V (seen live 2026-12-07, Enhanced HD): a picture of one's own placed at +2432 of block 79's bytes, copied into a page, with the HD slots naming an entry that holds the same picture at twice the size, drew on a battle unit in HD frame by frame in the block's frame layout (frames 0xD2.. on the unit).
- V (seen live 2026-12-06, the 143 pictures drawn with palette 0): nearly every block is the special poses of one named character (sitting, kneeling, lying, crying, wounded, praying, carried); a few hold props or marks: speech balloons (2), black silhouettes (16), letters (36), weapons (12, 13, 51, 127), books (128, 129), a chest (57), blood spray (110, 121) and a grid of numbers (131).

## Referenced by

- Observed behaviours: [EventSpritesDrawOnAnyUnit](../behaviors/EventSpritesDrawOnAnyUnit.md), [EventSpritesInStockScripts](../behaviors/EventSpritesInStockScripts.md), [GenericSheetsHaveFewUnusedPoses](../behaviors/GenericSheetsHaveFewUnusedPoses.md)

## Notes

Our names. EventSpriteHdTextures maps block n to the HD picture the HD drawing uses in its place.

## Open questions

? what the tail rows are for (they are not copied); ? why the stock frames 35..39 point below the picture (I: at the strip EventSprite_BindUnit fills); ? what the second HD entry of blocks 41, 66, 80, 85, 88, 123 and 135 holds.
