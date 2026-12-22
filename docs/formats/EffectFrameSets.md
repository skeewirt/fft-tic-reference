# EffectFrameSets

- **Kind:** file format
- **Area:** [Battle](../areas/battle.md)
- **Read by:** [EffectSprite_StepAnimation](../functions/EffectSprite_StepAnimation.md), [EffectSprite_EmitPieces](../functions/EffectSprite_EmitPieces.md), [EffectEmitter_Spawn](../functions/EffectEmitter_Spawn.md), [Effect_RunStateMachine](../functions/Effect_RunStateMachine.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Section 0 of a battle effect file: the frame sets of its sprites. A frame is a list of pieces, each a rectangle of the effect's picture drawn as one quad with four corners around the sprite's position. An emitter names its frame set (record +4, format EffectEmitters); its particles step through the set's frames as their animation says (format EffectAnimations). The game reads the section from + 4 (g_EffectFrameSets); offsets below count from there.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="set_count"></a>section 0 + 0 | set_count | `u32` | V | The number of frame sets (1 in 381 of the 399 game files, 2 in 17, 3 in 1); the game skips it (its pointer is the section + 4). |
| <a id="set_offsets"></a>+0 | set_offsets | `s16[set_count]` | V | Where each set's frame table starts. EffectSprite_StepAnimation reads it as a signed word at + 2 x the emitter's frame set byte (the particle keeps 2 x the byte in one byte, so a set number is 0..127). |
| <a id="frame_table"></a>+set_offset | frame_table | `u16[]` | V | One offset per frame, indexed by the frame number of the animation step (0..127). No count is stored: the tables of all sets lie back to back after the set offsets, the last one ending where the first frame starts. In 191 game files a 0 entry after the last table aligns the frames to 4 bytes. |
| <a id="word0"></a>frame +0 | word0 | `u16` | V | Not read by the game; the same as the frame's first piece word in 90 % of the game's frames. |
| <a id="piece_count"></a>frame +2 | piece_count | `s16` | V | The number of pieces (1..14 in the game's frames). The sprite primitive keeps it in a byte and is allocated again when it differs, so at most 255. |
| <a id="pieces"></a>frame +4 | pieces | `24 bytes each` | V | The pieces, drawn in order (EffectSprite_EmitPieces). |
| <a id="palette_word"></a>piece +0 | palette_word | `u16` | V | Bits 0..3 the palette row, bit 4 the second palette bank (palette id (w & 0xF) + 4 x ((w & 0x10) \| 0x1EC0)), bit 9 semi-transparent (byte +1 bit 0x02); the other bits are not read. |
| <a id="texture_page"></a>piece +2 | texture_page | `u16` | V | Copied whole to the quad's texture page. 0xA6 in 17,113 of the 22,884 game pieces, 0xE6, 0x26, 0xC6, 0x86, 0x66, 0x46, 0x06 in the rest (all page x 6, the video page column of the effect's picture; I: the PlayStation layout, bits 5..6 the blend). |
| <a id="rect"></a>piece +4 | rect | `u8[4]` | V | u, v, width, height of the rectangle in the effect's picture. The far edges are u + width and v + height added in one byte (add al at 0x140380C15 and 0x140380C29), so a sum past 255 wraps to a value before the start and the piece is drawn mirrored: u 71 with width 240 ends at 55, the 16 pixels 56..71 mirrored. A width or height of 128 or more is not mirrored by itself (v 8 with height 144 ends at 152). |
| <a id="corners"></a>piece +8 | corners | `s16[8]` | V | x, y of the top-left, top-right, bottom-left and bottom-right corners around the sprite's position, turned by the camera. |

## Behavior

- V (data, 399 game files): in 397 the section is the count, the set offsets, the frame tables and the frames in table order, one after another, with no frame shared by two entries.
- V (data): the section of effects 509 and 510 holds 9-byte records instead of frames; read by these rules their piece counts are negative, so nothing would be drawn. No ability in the game's ability tables (effect numbers and animations) names those two effects.
- V (seen live 2026-12-05): a frame added at the end of a set of the Potion's effect (a rectangle of 32 x 32 with corners 48 out from the centre) and shown by a new animation drew at that size in battle; so did the same frame as the only frame of a second frame set, named by an emitter's frame set byte. Sections 0 and 1 grew, every later section moved with its header dword, and the whole effect played.

## Open questions

? what word0 and the unread bits of the palette word were for.
