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
| <a id="gap"></a>+33280 | gap | `u8[512]` | I | Not read by BattleWepFile_Load. |
| <a id="effect_palettes"></a>+33792 | effect_palettes | `u16[16][16]` | V | 16 palettes for the effect pictures; also the first four rows of the next picture. |
| <a id="effect_picture_a"></a>+33792 | effect_picture_a | `u4[256][256]` | V | Drawn at x 512, y 0; rows 112..255 are then covered by effect_picture_b. Rows 4..111 hold slash streaks (seen in a picture of the data). |
| <a id="bank_11_palette"></a>+66560 | bank_11_palette | `u16[16]` | V | Copied into row 0 of palette bank 11 (ClutBank_CopyRow(file + 66560, 11, 0)). |
| <a id="effect_picture_b"></a>+67072 | effect_picture_b | `u4[144][256]` | V | Drawn at x 512, y 112: hit bursts and sparks (seen in a picture of the data). |

## Behavior

- V (data): the shipped file is 85,504 bytes, exactly +67072 plus 256 x 144 / 2.

## Notes

Our name. The battle_wep1 / wep2 / eff1 / eff2 _seq and _shp files beside it hold the sequences and frames that cut these pictures.

## Open questions

? how many bytes of +66560 make palettes (the next picture starts 512 bytes on); ? which effect palette each effect piece takes.
