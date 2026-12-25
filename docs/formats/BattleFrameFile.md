# BattleFrameFile

- **Kind:** file format
- **Extension:** `shp`
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A classic battle frame file (battle_<kind>_shp.bin): a header, 208 plain frame offsets and 208 water-variant offsets, and the frame records that place up to eight pieces of the 256 x 488 classic sprite sheet.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="water_table_offset"></a>0x0 | water_table_offset | `u32` | V | Offset of the 208 water-variant frame pointers, or 8 when the water variants are the plain frames (battle_mon_shp.bin and battle_other_shp.bin). |
| <a id="base_page_count"></a>0x4 | base_page_count | `u16` | V | Frames numbered below this draw from the base sheet page (rows 0..255); frames from it up are on the second page. 84 in battle_type1_shp.bin, 76 in type2, 61 in cyoko, 29 in mon, 255 in other. |
| <a id="unknown_6"></a>0x6 | unknown_6 | `u16` | ? | 255 in every stock frame file except battle_mon_shp.bin, where it is 43. |
| <a id="plain_offsets"></a>0x8 | plain_offsets | `u32[208]` | V | Offsets of the 208 plain frame records from the start of the copied plain frame data; unused slots are 0 (frame 0's record). |
| <a id="skipped"></a>0x348 | skipped | `u8[192]` | ? | Not read by the parser between the plain pointer table and the length word. |
| <a id="plain_data_size"></a>0x408 | plain_data_size | `u16` | V | Length of the plain frame data copied after this word. |
| <a id="plain_frame_data"></a>0x40A | plain_frame_data | `u8[]` | V | Frame records; each record starts with byte 0 = (piece count - 1) & 7 \| angle index << 3 and byte 1 = flags, then one 4-byte piece per piece: s8 x, s8 y from the ground point and u16 v = source column / 8 (bits 0..4), source row / 8 (bits 5..9), size code (bits 10..13), flip X (bit 14), flip Y (bit 15). |
| <a id="water_table"></a>water_table_offset | water_table | `varies` | V | When the first dword is not 8: 208 u32 offsets followed by 192 skipped bytes, a u16 length and the water-variant frame data (same record layout). |

## Behavior

- V (frame parser at 0x14026E484): it copies the plain frame data and adds its cursor to every plain offset, then does the same for the water data; the source row of a piece is counted on the sheet page the frame number selects (base_page_count).
- V: the renderer reads a frame's pieces last to first and a size code 14 piece as two stacked 48 x 24 pieces except for sprite ids 0x41 and 0x49 (SceneUnit_DrawFrame).

## Notes

The frame file table at 0x140785130 (rows 0 to 8) and its twin name the files for sprite attribute frame kinds: row 0 file 46 battle_type1_shp.bin, row 1 file 47 battle_type2_shp.bin, row 2 file 48 battle_cyoko_shp.bin, row 3 file 49 battle_mon_shp.bin, row 4 file 50 battle_other_shp.bin, row 6 file 51 battle_arute_shp.bin, row 7 file 52 battle_kanzen_shp.bin. The loader that reads rows 0 to 7 is at 0x14026F698.

## Open questions

? the 48 dwords skipped at 0x348..0x407; ? the meaning of the u16 at offset 6.
