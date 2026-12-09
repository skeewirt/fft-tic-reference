# HeldItemFrameFile

- **Kind:** file format
- **Area:** [Graphics](../areas/graphics.md)
- **Read by:** [HeldItemFrames_Parse](../functions/HeldItemFrames_Parse.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

fftpack/unit/battle_wep1_shp.bin and battle_wep2_shp.bin: the frames a held item (weapon, shield) is drawn with, per animation type. HeldItemFrames_Parse reads one; EquipSprite_BuildPieces draws from it.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="unknown_0"></a>+0 | unknown_0 | `u32` | ? | 0 in both stock files; not read by HeldItemFrames_Parse. |
| <a id="type_first_frame"></a>+4 | type_first_frame | `u16[32]` | V | First frame of each animation type (the item's equip category; 35 is drawn as 3, 32 and up as 21); a pose byte is added to it. Several types share a base (2..5, 7 and 8 share 40 in wep1). |
| <a id="frame_offsets"></a>+68 | frame_offsets | `u32[512]` | V | Offset of frame k in the frame data. |
| <a id="frame_data_length"></a>+2116 | frame_data_length | `u16` | V | Length of the frame data. |
| <a id="frame_data"></a>+2118 | frame_data | `u8[]` | V | Frames: byte 0 = (pieces - 1) \| angle index << 3 (at most 3 pieces are drawn), byte 1 = flags (0x60 to the page word, 0x01 kept), then 4 bytes a piece: x, y and a word w: column 8 x (w & 31), row 8 x (strip + (w >> 5)) kept as a byte in mode 1 (8 x ((w >> 5) & 31) in mode 2), size index (w >> 10) & 15, flip bits (w >> 13) & 6. |

## Behavior

- V (data, 2026-12-09): wep1 is 5,218 bytes with 422 distinct frame offsets, wep2 5,436 bytes with 449; in both, the pieces of a type's frames mostly use one row offset (the type's own rows), a few use another.

## Notes

Our name. The size index picks widths 1,2,2,2,3,3,3,4,4,4,4,4,5,5,6,7 and heights 1,1,2,3,1,2,3,1,2,3,4,5,2,4,6,7 (in 8 pixels) from g_CharaRectSizeTable and the table beside it (word_140673944).

## Open questions

? which of the two files a unit uses (body type); ? what file +0 is.
