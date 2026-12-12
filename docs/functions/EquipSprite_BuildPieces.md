# EquipSprite_BuildPieces

- **Address:** `0x14026BC60`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int EquipSprite_BuildPieces(uint8_t *unit, uint8_t *state, int16_t frame)`
- **Callers:** SceneUnit_UpdateMotion
- **Callees:** Item_GetEquipPalette, BattleAnim_PickProjectile, SoundCue_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the sprite piece records of a unit's held item for one animation frame.

## Behavior

- V: at the start it reads the equipment palette row of the item id at unit +336 (Item_GetEquipPalette) and keeps byte +1 of it (0 when the item has none).
- V: for each piece of the frame it writes a piece record whose texture row is 8 * (that byte + the frame piece's row value): the byte is the row of the item's picture in the equipment sheet, in steps of 8 pixels.
- V: returns 256 when the frame number is above 256 or the frame has no data (index -1).
- V (2026-11-21): the texture row is stored as one byte (the piece record's +5), so 8 * (strip + piece row) wraps past 255: no strip lies below the classic sheet's last row; the HD sheet (g2d entry 161) is the same sheet at twice the size.
- V (2026-11-21): the piece header is +4 = (frame flags & 0x60) | 9 and +6 = unit +22 + ((frame + 2) << 6) in mode 1 (state +2 = 1); mode 2 writes | 8 and leaves the strip out of the row.
- V (2026-11-21): the frame is offset per animation type (state +32 table indexed by unit +338, the type ItemSprite_LoadPalettes stores).
- V (data, 2026-11-21): the stock strips are 0..28 in steps of 2; per category see behavior HeldWeaponsDrawFromOneSheetPageByAByteRow.
- V (2026-12-01): each piece's x offset comes from word_140673850; when the unit's draw flags (+0x18) have bit 0x02 the offset is negated, so the held item is drawn mirrored about the hand.
- V (seen live 2026-12-01): after Rend Power's charge pose (motion 34) the bit stayed set into the next swing, and the sword was drawn beside the hand instead of in it.
- V (code read 2026-12-01): the held item is its own layer (scene unit +0x240) with its own sequence (layer +4, position +6) from its own table (layer +0x28; the human one has 256 entries); its pose bytes are numbers into the frame table (layer +0x20): frame = layer +20 + the word at frame table [2 * animation type] + the pose byte. So one pose byte names a different picture per weapon type. A body sequence picks the held item's sequence with the command 0xFF 0xF2 1 n (SceneUnit_StepSequence: layer 1, sequence n); the level attacks use n = 2 / 3 for the swords (motion 65), 0x18 / 0x19 for spears and poles (motion 78), 8 / 9 for guns (motion 81).
- V (seen live 2026-12-01): a sword holder playing the spear's level attack body (sequence 156) with the held item's sequence 0x18, and again with the gun's 8, drew the sword in chopping angles both times: a pose byte names the sword's own frame of that number, and the stock sword frames cover the angles of the sword's own motions.
- V (2026-12-02): the layer's mode word (state +2) decides what is written: mode 1 writes the list's page word (the frame's flag bits 0x60 with 9), the palette word and the pieces with the item's strip row; mode 2 the same with page 8 and no strip row; in any other mode only the piece count (list +3) and the angle (list +12) are written, and the list's page word, palette word and pieces stay as they are.
- V (2026-12-02): the angle (list +12) is tbl_SpritePieceAngles[frame record byte 0 >> 3]; it turns the piece about the unit's ground point.
- V (seen live 2026-12-02): a list of layer 1 written by a test while the layer's tick counter (+10) stayed 0 was drawn as written (the function is called only when the counter runs out): the level sword picture (column 25) at angles 307 and 512 and the tilted one (column 28) unturned, placed on the hands of the spear thrust's body frames, drew a sword thrust. Behaviour record: ABattleUnitDrawsFourSpriteLayersInItsOrderRow.

## State touched

- Calls: [Item_GetEquipPalette](Item_GetEquipPalette.md), [BattleAnim_PickProjectile](BattleAnim_PickProjectile.md), [SoundCue_Play](SoundCue_Play.md)

## Referenced by

- Called by: [SceneUnit_UpdateMotion](SceneUnit_UpdateMotion.md)
- Observed behaviours: [ABattleUnitDrawsFourSpriteLayersInItsOrderRow](../behaviors/ABattleUnitDrawsFourSpriteLayersInItsOrderRow.md), [HeldWeaponsDrawFromOneSheetPageByAByteRow](../behaviors/HeldWeaponsDrawFromOneSheetPageByAByteRow.md), [WeaponPoseFollowsTheEquipCategory](../behaviors/WeaponPoseFollowsTheEquipCategory.md)
- Reads file formats: [HeldItemFrameFile](../formats/HeldItemFrameFile.md), [HeldItemSequenceFile](../formats/HeldItemSequenceFile.md)

## Open questions

? the frame data layout (state +32 / +40 / +48 arrays).
