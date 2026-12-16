# BattleWepFile_Load

- **Address:** `0x14026EA7C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void BattleWepFile_Load(char *file)`
- **Callers:** sub_14026F698 (state 6 of the look loader)
- **Callees:** sub_140260718, ClutBank_CopyRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the battle weapon and effect file (format BattleWepFile) into place: the weapon palettes and the effect palettes into two tables of the sprite state, and its three 4-bit pictures and one palette row into the emulated video memory.

## Behavior

- V: copies the 512 bytes at file +0 (16 palettes) to 0x140D35750, the table ItemSprite_LoadPalettes picks a held item's two palettes from.
- V: sends the picture at file +512 to the video memory at x 576, y 0, 256 x 256 pixels (sub_140260718, which hands a rectangle of width / 4 to VramPage_CopyRect).
- V: copies the 512 bytes at file +33280 to 0x140D35950 (the copy loop indexes the source from 0x140D35950 and the destination from 0x140D35750 + 512, so the two bases cancel 0x200), and sends the picture at file +33792 to x 512, y 0, 256 x 256 pixels.
- V: copies the 16 palettes at file +66560 into all 16 rows of palette bank 11 (ClutBank_CopyRow(file + 66560, 11, 0, 1); seen live 2026-12-09 at video memory y 491), and sends the picture at file +67072 to x 512, y 112, 256 x 144 pixels, over rows 112..255 of the previous picture.

## State touched

- Calls: [ClutBank_CopyRow](ClutBank_CopyRow.md)

## Referenced by

- Reads file formats: [BattleWepFile](../formats/BattleWepFile.md)

## Notes

Our name. Format: BattleWepFile. sub_1401D4544 clears 0x140D35750 (0x400 bytes, both tables) with the other sprite state.

## Open questions

? what reads the effect palettes at 0x140D35950 (an attack effect takes the item's second weapon palette, bank 6).
