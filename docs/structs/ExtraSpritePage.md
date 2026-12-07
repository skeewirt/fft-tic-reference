# ExtraSpritePage

- **Kind:** structure
- **Area:** [Graphics](../areas/graphics.md)
- **Size:** 31976 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One of the two extra sprite pages (0x140CE3260 and 0x140CEAF48). A page holds either the second sheet (attack poses) of the unit that is acting, or an event character block. Frames 0xD2 and up of every unit draw from page 4 (this page 0) or page 5 (page 1, for a sequence of 600 or more).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="owner"></a>+0x0 | owner | `int32` | V | 255 free; 254 an event sprite is shown (opcode 0x59); a unit's scene slot \| 0x80 when a unit owns it (SceneUnit_LoadExtraPage, EventSprite_BindUnit). |
| <a id="in_use"></a>+0x4 | in_use | `int32` | V | 0 free; 254 after EventSprite_CopyToPage; 2 after EventSprite_BindUnit; EventSprite_CopyToPage refuses a page where it is not 0. |
| <a id="state"></a>+0x8 | state | `int32` | V | 3 after EventSprite_CopyToPage, 1 after EventSprite_BindUnit, 0 after an unbind (opcode 0x5D). |
| <a id="rect"></a>+0xC | rect | `video rectangle` | V | Where the page's picture goes in the emulated video memory (VramPage_CopyRect). |
| <a id="sequence_table"></a>+0x18 | sequence_table | `header + 64 pointers` | V | The table SceneUnit_StepSequence reads for sequences 500..563 (page 0) or 600..663 (page 1): sequence k at entry k + 1 (+0x20 + 8 k). |
| <a id="sequences"></a>+0x220 | sequences | `u8[1024]` | V | Copy of the block's sequence commands. |
| <a id="frames_a"></a>+0x620 | frames_a | `header + pointers` | V | Frame list SceneUnit_FrameRecord uses for a unit on a tile with depth: frame 0xD2 + f at entry f + 1 (+0x628 + 8 f). |
| <a id="frames_b"></a>+0xCA8 | frames_b | `u64[40]` | V | Frame list used otherwise (entry frame - 1 from +0x620, the same as +0xCA8 + 8 f); its pointers go to the second copy of the records. |
| <a id="frame_records_a"></a>+0x1328 | frame_records_a | `u8[480]` | V | First copy of the block's frame records. |
| <a id="frame_records_b"></a>+0x1508 | frame_records_b | `u8[480]` | V | Second, identical copy. |
| <a id="palettes"></a>+0x16E8 | palettes | `u16[16][16]` | V | The block's 16 palettes (EventSprite_ApplyPalette). |
| <a id="picture"></a>+0x18E8 | picture | `u4[200][256]` | V | The block's picture (classic drawing). |

## Behavior

- V (code read): the HD drawing names a page's picture by HD sheet slot 16 + page (0x142E7FEAC + 4 x page) and slot 0x142E7FEF4 + 4 x page; EventSprite_LoadTask writes EventSpriteHdTextures[n] and that value + 140 there, SceneUnit_LoadExtraPage writes the acting unit's second sheet entry.
- V (code read): SceneUnit_UpdateMotion gives an acting unit a page only when one is free (owner 255); with both pages held by event sprites an acting unit's attack frames get no pieces.

## Referenced by

- Observed behaviours: [EventSpritesDrawOnAnyUnit](../behaviors/EventSpritesDrawOnAnyUnit.md)

## Notes

Our names. Offsets from the page start; page 1 = page 0 + 0x7CE8.

## Open questions

? what the second HD slot (value + 140) holds for an event sprite.
