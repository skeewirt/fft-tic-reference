# SpriteSheetPortraitAndPartFiles

- **Kind:** observed behaviour
- **Scope:** engine (sprite sheet, classic file and portrait files)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [sub_1403D2450](../functions/sub_1403D2450.md), [PackFile_ReadEntry](../functions/PackFile_ReadEntry.md), [GameData_ReadSectors](../functions/GameData_ReadSectors.md), [CharaPalette_LoadClassic](../functions/CharaPalette_LoadClassic.md), [CharaRender_BuildAtlasTexture](../functions/CharaRender_BuildAtlasTexture.md), [FaceTexture_FormatName](../functions/FaceTexture_FormatName.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit sprite is two HD sheet entries plus a classic file whose first 0x200 bytes are its palettes; a portrait is a texture plus a part file that the game asks for by name.

## Behavior

- V: an HD sheet is the pair of g2d.dat entries named by SpriteHdEntryByShape row L and the next; the game loads each with sub_1403D2450(g2d, n, n + 1) and PackFile_ReadEntry(g2d, n, out), which inflates it (a 16-byte YOX block header, then zlib). A generic job's pair is 131072 + 118784 bytes inflated (512 x 512 and 512 x 464, 4 bpp).
- V: the palette the sheet is drawn with is the first 0x200 bytes (16 palettes of 16 BGR555 colours) of the classic sprite file named by SpriteClassicFilesByShape row L (file number, size), read by GameData_ReadSectors.
- V: a portrait is ui/ffto/common/face/texture/wldface_<F>_<c>_uitx.tex plus the part file textureparts/wldface_<F>_<c>_uitx.utexpt that names it.
- V (live 2026-11-10): an HD sheet is the classic 256 x 488 sheet at twice the size in both directions, rows 0..255 in the first entry and 256..487 in the second, 4 bpp with the left pixel in the low nibble: a PlayStation-format sprite with every pixel doubled drew correctly.
- V (the part file of a stock portrait, read 2026-11-19): a portrait texture is 520 x 388 and its part file names eight parts of 128 x 192: Eye00 (1, 1), Eye01 (131, 1), Eye02 (261, 1), Mouth00 (1, 195), Mouth01 (131, 195), Mouth02 (261, 195), Mouth03 (391, 195) and All (391, 1).
- M (data, all 149 stock HD sheets of 512 x 976, read 2026-12-09): the sheet keeps the classic sheet's small portrait, at (160, 912)-(256, 976) of the HD sheet (the classic (80, 456)-(128, 488) doubled), lying on its side: turned 90 degrees counter-clockwise it is 64 x 96 upright. Its colours are palette row 8 of the shape's classic file, the file `SpriteClassicFilesByShape` names (rows 0..7 give scrambled colours); story files fill only row 8 of rows 8..15, generic ones more.
- V (data, 2026-12-09): the classic file holds the same portrait at 1x in its uncompressed rows 256..287 (file +0x8200 .. +0x9200), x 80..128, also sideways; drawn with row 8 it is clean on every stock sheet. The HD copy differs from it at scattered single pixels whose colour number lies between its neighbours' numbers (30 to 56 % of the isolated pixels against 3 to 11 % of the others, the same in the battle frames), I: a 2x upscale made on colour numbers. In a body such a number falls inside a shade ramp; in a portrait it can fall on a slot the picture does not use, so the HD portraits show stray colours (file 192: slot 4 is bright green, (0, 248, 48), on 51 pixels, 45 of them isolated).
- V (code): the classic file's compressed part from +0x9200 is copied raw (12,500 bytes) into the look pool record by sub_14026E838 and expanded by sub_1400CB5B4 into 25,600 bytes (200 rows of 256 pixels): a stream of 4-bit values read high half first, a non-zero value is one pixel, a 0 is followed by a count of clear pixels (next value; 0 = the count is one more value, 7 = two values low first, 8 = three values). Decoded on file 158 it holds the extra frames (arms and special poses), not the portrait. ? whether Enhanced ever draws the in-sheet portrait (its portraits are the wldface textures above).
- V (data, 2026-12-25, 24 stock classic files packed again from their own expanded pixels, identical byte for byte): in that stream each pair of pixels is stored right pixel first. A run of 1 to 6 or 9 to 15 clear pixels is 0 and the length in one value; 7 and 8 cannot be written that way (they are the marks for longer runs) and are 0, 0 and the length; 16 to 255 is 0, 7 and two values low first; 256 to 4095 is 0, 8 and three. The longest stock stream is 9,909 bytes of the 12,500 the game copies. Rows 256..455 of the classic sheet are what it holds: the file is the palettes (+0x000), rows 0..255 (+0x200), rows 456..487 (+0x8200) and the stream (+0x9200).
- M (data, 2026-12-09, every stock HD sheet): the face texture of a sheet's own portrait is wldface_<FaceNumber_Remap(shape)>_08: its 'All' part is the in-sheet portrait redrawn at 128 x 192 with clean colours (compared by eye on every sheet; e.g. shape 40 -> face 195, 45 -> 58, 87..92 -> 96). The portrait-code chain gives a unit's face, which can differ (shape 40: code 0x12 -> face 33, another character; shape 28: face 186, which no pack holds). The eight townsfolk sheets 74..81 have no face texture.
- M (one stock portrait, face 096): the eye parts are drawn only in their rows 0..125 (the head down to the eyes: open, half shut, shut), the mouth parts only in their rows 117..192 (the chin and bust with four mouth shapes), All holds the whole picture; the ground around the figure is clear (20 % of All), the edges are softened (alpha steps, 260 colours in All).
- M (2026-11-19, the 108 humanoid sheets, the 288 plain rows of each classic file against the same rows of the HD sheet): every HD sheet lies exactly over its classic sheet at twice the size (no sheet matches better moved by a pixel) and uses the same colour slots, but it is not the classic sheet with its pixels doubled: 59.7 % of the drawn pixels equal the doubled classic pixel (39.7 % to 67.1 % by sheet), 44 % of the 2 x 2 blocks are one colour, in 21 % of the blocks the classic pixel's colour does not appear at all, about 12 % of the doubled drawn area is empty in the HD sheet and 9 % of the HD drawn area is empty in the doubled one.
- M (same pairs): 79.4 % of the drawn HD pixels have a colour of the 3 x 3 classic neighbourhood they lie in; the classic edge rule Scale2x reproduces 63.0 % of them.
- V (format of a .utexpt part file, stock icon and face files): +0 the texture path's offset P, +8 the part count n, n records of 20 bytes from +0x0C (name offset relative to the record, x0, y0, x1, y1; record 0 is the whole texture), P = 0x0C + 20 n, then the NUL-terminated path and the part names.
- M (data, 2026-12-10, the Knight's sheets, shapes 100 and 101): about a quarter of a stock HD sheet's drawn pixels lie outside every cell the type1 frame records name (28,029 of 115,341 on the male sheet, 28,493 on the female): extra chest, leg and cape pieces of special poses, a head at the top right and the portrait block. A sheet redrawn piece by piece must keep those pieces where they are as well as the cells.
- M (seen live 2026-12-10, the roster): the menus draw a unit sprite wider than tall: fitting a known frame to a capture of the roster gave 1.65 x 1.50 capture pixels per HD pixel (x / y = 1.10, correlation 0.93). Art drawn for square pixels therefore looks squat there unless it is drawn 1/1.10 narrower; the same art narrowed that way and seen in a battle looked right to the eye.
- M (data, 2026-12-10): the generic Knight's portraits are faces 100 (male) and 101 (female), five colours each (wldface_100_08 .. _12, wldface_101_08 .. _12); their CharShape rows (100, 101) have char_clut 0, so no CharCLUT row changes the Knight's colours and the classic file's palette rows are what is drawn.

## Notes

Not yet seen: a sheet of another size, the classic graphics mode.

## Open questions

? what else reads a classic file (classic graphics mode draws the classic sheet itself); ? whether any reader bounds a g2d entry number.
