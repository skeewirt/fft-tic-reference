# ASpriteFrameIsPiecesOfOneSheetPage

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [SceneUnit_DrawFrame](../functions/SceneUnit_DrawFrame.md), [SceneUnit_FrameRecord](../functions/SceneUnit_FrameRecord.md), [SceneUnit_BuildExtraPageList](../functions/SceneUnit_BuildExtraPageList.md), [SpriteFrames_TableForSprite](../functions/SpriteFrames_TableForSprite.md), [g_SpriteFrameTables](../globals/g_SpriteFrameTables.md), [g_CharaRectSizeTable](../globals/g_CharaRectSizeTable.md), [tbl_SpritePieceAngles](../globals/tbl_SpritePieceAngles.md), [g_HeldItemSpriteTables](../globals/g_HeldItemSpriteTables.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A frame of a battle unit's body sprite is a record of up to 8 pieces, each a rectangle of the unit's sheet placed from the unit's ground point. The sheet has two pages: the frames below the frame table's count draw from the base page, the frames from it up from the attack page, which is loaded only for the units that act. One frame draws from one page.

## Behavior

- V (code read): a frame record is byte 0 = (pieces - 1) & 7 | angle index << 3, byte 1 = flags (0x60 go to the list's page word, 0x61 to every piece), then 4 bytes a piece: x and y (signed pixels from the ground point) and a word: source column (bits 0..4, x 8 pixels), source row (bits 5..9, x 8), size code (bits 10..13), flips (bit 14 left-right, bit 15 top-bottom).
- V (code read): the size codes of g_CharaRectSizeTable, in pixels: 0 8x8, 1 16x8, 2 16x16, 3 16x24, 4 24x8, 5 24x16, 6 24x24, 7 32x8, 8 32x16, 9 32x24, 10 32x32, 11 32x40, 12 40x16, 13 40x32, 14 48x48, 15 56x56.
- V (game data, read live 2026-12-02): the stock records never set byte 1 (300 body records and 420 held-item records read).
- V (code read): the list of a frame below the table's count gets the unit's own page word; a frame from the count up gets page 4 or 5, the two extra pages (SceneUnit_LoadExtraPage), and only for the unit that owns one. One list has one page word, so a frame cannot hold pieces of both pages.
- V (game data, read live 2026-12-02): in the type-1 human table the count is 84; a human attack frame is four pieces: an arm (drawn on top), the head, the torso with the legs, the other arm (drawn under them). The spear thrust is frames 103, 104 (ready) and 107, 108 (strike) from the front and 152, 153, 156, 157 from behind; the punch 92, 93, 97, 98, 99 and 141, 142, 146, 147, 148.
- V (game data, read 2026-12-20 from battle_type1_seq.bin): the bare-hand punches are sequences 122, 124 and 126 (seen from the front; the next odd sequence from behind, the same frames + 49). 124, the straight punch: frame 92 for 4, 0xFF 0xCD (2 back), 93 for 8, 0xFF 0xD4 00 (the swing sound), 92 for 2, 0xFF 0xD1 (2 forward), 97 for 2, 98 for 2, 0xFF 0xDE (the hit), 0xFF 0xD4 01 (the blow's sound), 99 for 14, 99 for 2, 0xFF 0xD6 0xFE (hold while the effect plays), 98 for 2, 97 for 4, return. 122 is the same with 94, 95, 96 in place of 97, 98, 99 (the fist higher), 126 with 97, 100, 101, 102 (lower, 0xFF 0xD2 one more forward).
- I (from sequence = motion x 2): sequence 124 is motion 62, the motion of Aurablast and Doom Fist (exe.ability.presentation .motion 62), so both play the straight punch.
- V (seen live 2026-12-06, a battle, Enhanced HD): with every entry 0..83 of the type-1 table (and 0..75 of the type-2 table) pointed at the record of one frame, every human unit standing idle showed that pose on its tile in its own sprite: frame 21 (kneeling), 23 (lying face down), 28 (both arms up), 57 (waving), 36 (reaching out); the units were not hurt or KO'd. Restoring the pointers stood them up again.
- V (seen live 2026-12-06, a battle, Enhanced HD): new frame records written outside the game's data (a fresh buffer in the process) and pointed at from entries 0..83 of the type-1 table drew the same way: four party units held a pose built from their own base-page pieces (a bow, arms wide open, hands clasped overhead) for seconds while the others walked in place, and switching the pointers back returned them to the idle walk at once. A scene unit's frame table is the pointer at its record +536 (and +552): the generic Chemist's pointed at the type-2 table (group 1, +3336), so it kept walking.
- V (seen live 2026-12-02): frame numbers 182..207 of the type-1 table are spare (all one unused record); a record pointer written at 182 was drawn when a sequence showed frame 182.
- V (game data, read live 2026-12-02): a sword has two pictures on its strip of the weapon sheet, 24 x 16 each: level at column 25 and tilted at column 28. The stock sword poses use them with the angles of tbl_SpritePieceAngles; the spear's level thrust poses lie along the ground direction on screen (the shaft at about 153 degrees from the front and -153 from behind, measured on the pieces).
- V (seen live 2026-12-02): a sword drawn with the level picture turned 307 and 512 units and with the tilted picture unturned, its hilt on the gripping hands of the spear thrust's frames, read as a thrust from all four facings.

## Open questions

? the frame groups 1..5 (their counts and spare numbers); ? the tables of frames 0xD2 and up.
