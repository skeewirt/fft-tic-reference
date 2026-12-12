# HeldWeaponsDrawFromOneSheetPageByAByteRow

- **Kind:** observed behaviour
- **Scope:** engine (battle sprites, the weapon a unit holds)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md), [sub_140260CF0](../functions/sub_140260CF0.md), [HdLayer_ResolveQuadTexture](../functions/HdLayer_ResolveQuadTexture.md), [HdQuad_SheetRect](../functions/HdQuad_SheetRect.md), [HdLayer_BuildTextures](../functions/HdLayer_BuildTextures.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The weapon a unit holds is drawn from one sheet: g2d entry 161, 512 x 512 pixels at 4 bits a pixel in the HD renderer (the classic sheet's 256 x 256 drawn twice the size), in HD sheet group 2. An item picks its strip with byte +1 of its palette row; the texture row of every weapon piece is stored as one byte, so no strip lies below the sheet's last row.

## Behavior

- V: EquipSprite_BuildPieces writes the piece header +4 = (frame flags & 0x60) | 9 in mode 1 (| 8 in mode 2) and +6 = object +22 + ((sub-state + 2) << 6), the sub-state 0..2 of the object's three equipment states.
- V: in mode 1 each piece's texture row is the byte 8 * (strip + the frame piece's row bits); in mode 2 the strip is not added.
- V: sub_140260CF0 maps a piece of kind 9 to the HD draw id 10083 + HdSheetGroup_ClaimClutEntry(2, the piece's palette word) and sets dword_142E7FEB4 (g_HdWeaponSheetEntry) to 161; kind 11 uses group 3 and entry 160, kind 30 group 14 and entry 158; kind 8 has no HD branch.
- V: HdSheetGroup_ClaimClutEntry keeps each of a group's 16 slots' palette word at group + 2564 + 8 x slot and returns slot 0 without claiming when all 16 are taken.
- V: HdLayer_ResolveQuadTexture sends draw ids 10083..10098 to group 2 (0x142EB0910); HdQuad_SheetRect turns the quad's UVs into the rectangle (2 x the smallest u, 2 x the smallest v, the sizes rounded up to powers of two) that HdSheetGroup_FindOrAddPiece looks up (the call at 0x14041AFE8).
- V: HdLayer_BuildTextures reads a group's sheet entry into a buffer of 0x80000 bytes allocated once (512 wide, 4 bits a pixel: 2,048 rows) and keys a group texture by the palette colours and the rectangle.
- V (2026-12-10): the entry is read whole with no size bound and HdGroup_BuildPiece reads any row a rectangle names; tested limit: with a group 2 buffer larger than 0x80000 bytes and an entry 161 of ten 512-row pages, a held weapon whose rectangle named rows 3072..3583 was drawn from them.
- V (data, corrected 2026-12-12): entry 161 of the shipped g2d.dat inflates to 131,072 bytes; the stock strips (byte +1 of the palette rows) are 0..6 in steps of 2 for knives, 8 and 10 for ninja blades, 0..6 and 14 for swords, 12 and 14 for knight's swords, 16 and 18 for katanas, 22 and 24 for rods, 26 and 28 for staves, 0 and 3 for axes, flails, crossbows and bows, 0..6 for spears and poles, 0 and 6 for shields, 0 for the rest.
- V (data, 2026-12-12): ninja blades, swords, knight's swords, katanas, rods and staves (types 2..5, 7, 8) draw the same frames: a level picture at classic (200, 0) and a tilted one at (224, 0), 24 x 16 each, plus the strip; six of their 46 frames (40..45 of the block) also cut (224, 16), the place of the next strip's tilted picture: see the behaviour line on Iaido. Axes and flails (6, 9) cut three 24 x 24 pictures at (128..199, 152); knives (1) two 16 x 16 at (0..31, 72); spears and poles (15, 16) 40 x 16 at (0..79, 152); shields (19) six 16 x 24 at (80..127, 152..199). The other types cut pictures in several places (bows, crossbows, bags, cloths).
- V (seen live 2026-12-12): with a marker box drawn on the sheet at classic x 224, y 8 x (strip + 2), 24 x 16, for a katana and for a sword, Iaido (motion 115) showed that picture held level in front of the unit at head height during the draw (seen from the back it covered the head); a sword's ordinary swing never drew it. So a katana is drawn from three places of the sheet (level, tilted, and the Iaido picture one strip pair below the tilted one); on the stock sheet a katana at strip 16 takes its Iaido picture from where strip 18 has its tilted picture.
- V (data, 2026-12-12): in fftpack/unit/battle_wep1_seq.bin the weapon sequences that show frames 40..45 of the sword block are 69..88 (a spinning blade, then 40..45, then a swing) and 0, 43, 44; the body sequences of battle_type1..4_seq.bin start the weapon layer (0xFF 0xF2 01 n) with 86 / 87 in sequences 230 / 231 (motion 115: abilities 76..85, the ten Iaido draws, and 351) and 88 in sequence 238 (motion 119, type1 and type3). ? the file's sequence 0 opens with frame 41, yet the ordinary swing (body sequence 128 starts sequence 0) never drew the picture live: the layer table the game reads (image + 0xD383D0) may differ from the file.
- V (code): EquipSprite_BuildPieces stores 8 x (strip + (w >> 5)) in a byte with no mask, so only (strip + the piece's row) mod 32 counts: a strip past the bottom wraps to the top rows of the sheet. Seen live 2026-12-12: an axe whose strip put its pictures on row 32 drew the pictures at the top rows (0..23) of the sheet it was read from.
- V (tested limit, seen live 2026-12-12): a held sword whose pictures sat on classic rows 240..255 (strip 30) drew only a thin line; the same pictures on rows 208..223 (strip 26) drew whole. I: the piece's bottom edge, 256, does not fit the one-byte texture coordinate, so a picture must end above the sheet's last row.
- I: a category's frames sit at their own places on the sheet and the strip moves them down, so one strip number names different art in different categories.
- V: the three equipment states EquipSprite_BuildPieces steps (sub-state 0..2, scene unit +0x240 + 72 x n) are the sequence layers 1..3 of 0xFF 0xF2 (the body is the layer at +0x1F8), so the held weapon (layer 1) draws from palette row +2 = bank 5, the item's high-nibble palette (seen live, behaviour line of BattleWepFile), and the slash (layer 2) from row +3 = bank 6, the low-nibble palette.
- V (seen live 2026-12-09): the Chicken and Toad forms draw from entry 160 with the palette row at the unit's own slot (scene unit +22, y 483), which then holds a palette of fftpack/unit/battle_other_spr.bin with the transparency bit (0x8000) set on every colour: palette 0 for the Chicken, palette 5 for the Toad (a generic unit each, forms set through BattleUnit_SetStatusVisual and SceneUnit_ApplyStatusVisuals). On Ramza the Toad drew green but his slot's palette row kept his own colours (?).
- V (data): entry 160 lays out Chicken frames in rows 0..95, Toad frames in rows 96..191 (x 0..439), crystals in rows 196..235 and chests at x 440..511.
- V (seen live 2026-12-09): a crystal and a chest left by a KO counter running out draw from entry 160 with the palette row at their slot (scene object +22) holding a palette of fftpack/unit/battle_other_spr.bin, which holds 32 palettes (1,024 bytes) before its 256 x 256 picture: an enemy's crystal (form 155, palette byte +11 = 1) palette 11, a party unit's chest (form 158, palette byte 0) palette 16. V (code): SceneUnit_RunPlacement picks palette 10 (crystal), 0 (Chicken), 5 (Toad) or 16 (chest) plus the colour-set byte +11. Palettes 10..14 are crystal colours, 16..19 chest colours (wood, blue, red, green).
- V (code; the slash seen live 2026-12-09): kind 8 (mode 2, no strip) draws from texture page 8, the video memory at x 512 where BattleWepFile_Load puts the effect pictures (slash streaks and hit bursts); with no HD branch for kind 8, the attack effects keep the classic picture in the HD renderer (a sword's slash showed the classic pixels at the HD layer's scale).
- V (data, 2026-12-09): entry 160 (kind 11) holds the Chicken and Toad sprites, treasure chests and crystals; entry 158 (kind 30) the battle item pictures in the classic item grid at twice the size (ItemIcon_Set: column (tile + tile / 15) mod 16, row tile / 15 + 2, 32 x 32 HD pixels a tile).
- V (seen live 2026-12-09, world map after a load): the 16 palettes ItemIcon_Set points at (video memory x 640 + 16 x (p mod 8), y 254 + p / 8) are byte for byte palettes 0..15 of fftpack/event_item_bin.en.bin from +32768.

## Notes

Seen in a picture of the shipped entry (corrected 2026-12-12): most of the sheet holds art, with gaps (for example the sword column's strip 30 and areas between the frame columns). The classic renderer (graphics level below 2.0) reads the classic sheet from the emulated video memory instead.

## Open questions

? the art of entry 158 (kind 30) beyond the battle item pictures; ? which units take colour sets 2..4; ? where Ramza's Toad colours come from.
