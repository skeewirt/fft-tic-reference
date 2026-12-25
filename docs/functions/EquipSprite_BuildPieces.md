# EquipSprite_BuildPieces

- **Address:** `0x14026BC60`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int EquipSprite_BuildPieces(uint8_t *unit, uint8_t *state, int16_t frame)`
- **Callers:** sub_14026CAA4
- **Callees:** Item_GetEquipPalette, BattleAnim_PickProjectile, SoundCue_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the sprite piece records of a unit's held item for one animation frame.

## Behavior

- V: at the start it reads the equipment palette row of the item id at unit +336 (Item_GetEquipPalette) and keeps byte +1 of it (0 when the item has none).
- V: for each piece of the frame it writes a piece record whose texture row is 8 * (that byte + the frame piece's row value): the byte is the row of the item's picture in the equipment sheet, in steps of 8 pixels.
- V (corrected 2026-12-19): returns 256 when the layer's sequence number (state +4) is above 256 or the sequence pointer is -1; the frame number is not bounded.
- V (2026-11-21): the texture row is stored as one byte (the piece record's +5), so 8 * (strip + piece row) wraps past 255: no strip lies below the classic sheet's last row; the HD sheet (g2d entry 161) is the same sheet at twice the size.
- V (2026-11-21): the piece header is +4 = (frame flags & 0x60) | 9 and +6 = unit +22 + ((frame + 2) << 6) in mode 1 (state +2 = 1); mode 2 writes | 8 and leaves the strip out of the row.
- V (2026-11-21): the frame is offset per animation type (state +32 table indexed by unit +338, the type ItemSprite_LoadPalettes stores).
- V (data, 2026-11-21): the stock strips are 0..28 in steps of 2; per category see behavior HeldWeaponsDrawFromOneSheetPageByAByteRow.
- V (code read 2026-12-19): it plays the layer's sequence: state +40 is a flat array of sequence pointers indexed by the sequence number (state +4; no header), state +6 the read position, state +32 the frame table (32 type-base words, then frame pointers at +64), state +48 the piece list. The frame shown (state +8) = the frame offset (state +20) + the type base [unit +338] + the frame byte; the tick counter (state +10) = the base wait (state +18) + the wait byte.
- V (code read 2026-12-19): commands (0xFF and a byte), with their argument bytes: 0xD3 d jumps d - 2 bytes while g_ActionEffectBusy is 1, 0xD6 d while it is not 0; 0xD5 starts the sequence again; 0xD8 n sets the frame offset (signed); 0xD9 two bytes (BattleAnim_PickProjectile); 0xDB n sets the base wait (signed); 0xDD n calls sequence n, 0xDC returns; 0xDF sets the list's angle to 0 and 0xE5 a b to the word b << 8 | a; 0xE2 n sets the unit's order row (+26); 0xEB / 0xEC flip bit 4 / 2 of state +24; 0xF2 a b starts layer a with sequence b (as SceneUnit_StepSequence's); 0xF6 n plays sound cue n - 1 unless the unit's +143 has bit 2; 0xF9 a b adds to the unit's words +100 and +102; 0xFC d n loops back to d bytes from its 0xFF byte n times; 0xFD d jumps; 0xFE ends the layer (active word and counter 0); 0xFF stops the counter and keeps the frame. Argument bytes of the others: 0xD7, 0xE3, 0xE4, 0xE9, 0xED..0xF0, 0xF3..0xF5 one; 0xE6..0xE8, 0xEA, 0xF1, 0xF8, 0xFB two; 0xF7, 0xFA three; any other none.
- V (code read 2026-12-19): after the commands it writes the frame: the list's piece count, its angle tbl_SpritePieceAngles[record byte 0 >> 3] (negated when the unit's draw flags +24 have bit 0x02), so an angle set by 0xE5 or 0xDF lasts only until the next frame; at most 3 pieces are written.
- V (seen live 2026-12-19): a list angle written after the build lasts until the next one: one piece written 40 pixels above the unit's ground point was drawn there at angle 0 and level with the feet beside the unit at 1024; four pieces placed by x' = x cos a - y sin a, y' = x sin a + y cos a (y down, a = angle x 2 pi / 4096) landed on the circle they were placed for, on a mirrored unit with the angle negated as the game does.

## State touched

- Calls: [Item_GetEquipPalette](Item_GetEquipPalette.md), [BattleAnim_PickProjectile](BattleAnim_PickProjectile.md), [SoundCue_Play](SoundCue_Play.md)

## Referenced by

- Called by: [SceneUnit_UpdateMotion](SceneUnit_UpdateMotion.md)
- Observed behaviours: [ABattleUnitDrawsFourSpriteLayersInItsOrderRow](../behaviors/ABattleUnitDrawsFourSpriteLayersInItsOrderRow.md), [EffectLayersPlayTheEffectFileSequences](../behaviors/EffectLayersPlayTheEffectFileSequences.md), [HeldWeaponsDrawFromOneSheetPageByAByteRow](../behaviors/HeldWeaponsDrawFromOneSheetPageByAByteRow.md), [TheOverhandThrowSharesItsPosesWithTheClothAttack](../behaviors/TheOverhandThrowSharesItsPosesWithTheClothAttack.md), [TheWeaponSheetHoldsPicturesNoWeaponShows](../behaviors/TheWeaponSheetHoldsPicturesNoWeaponShows.md), [UnitPaletteRowsAreOnePerDrawingSlot](../behaviors/UnitPaletteRowsAreOnePerDrawingSlot.md), [WeaponPoseFollowsTheEquipCategory](../behaviors/WeaponPoseFollowsTheEquipCategory.md)
- Reads file formats: [HeldItemFrameFile](../formats/HeldItemFrameFile.md), [HeldItemSequenceFile](../formats/HeldItemSequenceFile.md)

## Notes

The command byte is dispatched by a chain of subtractions, so the command numbers above are not constants in the code.

## Open questions

? what bits 4 and 2 of state +24 change (0xEB / 0xEC); ? the commands that only skip their argument bytes.
