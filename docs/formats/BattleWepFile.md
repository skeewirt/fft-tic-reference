# BattleWepFile

- **Kind:** file format
- **Area:** [Graphics](../areas/graphics.md)
- **Read by:** [BattleWepFile_Load](../functions/BattleWepFile_Load.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

fftpack/unit/battle_wep_spr.bin (85,504 bytes): the held-weapon picture and the attack-effect pictures of battle, each with its own palettes. BattleWepFile_Load puts it into place.

## Layout

| Offset | Part | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="weapon_palettes"></a>+0 | weapon_palettes | `u16[16][16]` | V | 16 palettes of 16 colours (15-bit); a held item's palette row picks two of them (ItemSprite_LoadPalettes). |
| <a id="weapon_picture"></a>+512 | weapon_picture | `u4[256][256]` | V | The weapons, 256 x 256 at 4 bits, two pixels a byte; drawn at x 576 (texture page 9). The HD renderer draws g2d entry 161 in its place. |
| <a id="effect_palettes"></a>+33280 | effect_palettes | `u16[16][16]` | V | 16 palettes copied to 0x140D35950; in the shipped file byte for byte the same as weapon_palettes. |
| <a id="effect_picture_a"></a>+33792 | effect_picture_a | `u4[256][256]` | V | Drawn at x 512, y 0; rows 112..255 are then covered by effect_picture_b. Rows 0..111 hold slash streaks (seen in a picture of the data). |
| <a id="bank_11_palettes"></a>+66560 | bank_11_palettes | `u16[16][16]` | V | 16 palettes copied into all 16 rows of palette bank 11 (ClutBank_CopyRow(file + 66560, 11, 0, 1)); seen live 2026-12-09 at video memory y 491, x 0..255. Dark ramps (two of them all black). |
| <a id="effect_picture_b"></a>+67072 | effect_picture_b | `u4[144][256]` | V | Drawn at x 512, y 112: hit bursts and sparks (seen in a picture of the data). |

## Behavior

- V (data): the shipped file is 85,504 bytes, exactly +67072 plus 256 x 144 / 2.
- V (seen live 2026-12-09): ItemSprite_LoadPalettes runs when an action starts: a Diamond Sword (row byte 0x81) written into Ramza's battle record mid-turn changed his y 485 / y 486 palettes from 14 / 0 to 8 / 1 at the start of his attack, and the slash streak of that swing was drawn orange and white (palette 1; the 0 palette is blue), with the classic pixels in the HD renderer.
- V (seen live 2026-12-09, Siedge Weald random battle): video memory y 485 (palette bank 5) at x 16 x scene slot held the high-nibble weapon palette of each unit's item (Broadsword, row byte 0xE0: palette 14; Iron Sword, 0x30: palette 3; monsters palette 0) and y 486 (bank 6) the low-nibble one (palette 0 for all of them).

## Notes

Our name. The battle_wep1 / wep2 / eff1 / eff2 _seq and _shp files beside it hold the sequences and frames that cut these pictures.

## Open questions

? which palette the hit bursts (effect_picture_b) take and which actions draw them (a plain sword hit drew none: the target flashed white); ? what reads 0x140D35950 and bank 11.
