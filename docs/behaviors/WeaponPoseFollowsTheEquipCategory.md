# WeaponPoseFollowsTheEquipCategory

- **Kind:** observed behaviour
- **Scope:** engine (battle sprites, weapon attack motion)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [ItemSprite_LoadPalettes](../functions/ItemSprite_LoadPalettes.md), [BattleAnim_SelectWeaponMotion](../functions/BattleAnim_SelectWeaponMotion.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

ItemSprite_LoadPalettes stores a weapon's animation type at object +338 from its equipment category (item record byte +5): category 35 becomes 3, any other category of 32 or more becomes 21, and a category below 32 is its own type; BattleAnim_SelectWeaponMotion picks the attack motion from that type, and types 19..23 have no motion.

## Behavior

- V: ItemSprite_LoadPalettes loads the two palettes the item picks (its palette row byte 0, a nibble each) into rows 5 and 6 of the object's palette bank (object +8) with sub_1402F7594(palette, row, bank, 0), which copies the 16 colours at once (sub_1402F74D8), and stores the item id at object +336.
- V: the same function writes the type to object +338; EquipSprite_BuildPieces adds a per-type offset (state +32 table indexed by +338) to the frame it draws.
- V (table): exe.battle.weapon_hit_sound_cues holds 3 rows of 32 entries.
- V (seen live 2026-11-30): the sprite layers a sequence starts with 0xFF 0xF2 (layer 1 the weapon, layer 2 the slash) take their frames through the same per-type offset. One sword swing (body frames of sequence 130, layer 1 sequence 2) drew layer 1 frames 0x30, 0x2E, 0x2F, 0x39, 0x3A, 0x3B, 0x34 and layer 2 frames 0x15..0x17 with type 3 (item 19, a sword), and layer 1 frames 0x18D, 0x18B, 0x18C, 0x196.. and layer 2 frames 0xA5..0xA7 with type 21; on screen, type 21 drew the blade lying flat at the unit's feet during the wind-up and a striped shape at its feet after the swing. Writing +336 = 19 and +338 = 3 once the action had started brought back the type-3 frames and the stock picture.
- V (seen live 2026-11-30): BattleAct_Step sets the type at the start of every action from the action's item word, and ability 148 (Throw Stone) gives type 21 with item 0 even for a unit holding a sword, so a sword swing played for that ability (tested by giving it a motion with sword frames) draws the wrong weapon frames.
- V (seen live 2026-11-30): a unit with both hands empty attacked a lower target with motion 61 (type 0): body sequence 122, frames 0x5C..0x60, and no 0xFF 0xF2 layer (the layer states stayed unchanged).
- V (data, corrected 2026-11-23): the job rows' equipment mask (exe.job.equip_flags, 5 bytes) has 40 category bits, read most significant bit first (Item_CanUnitEquip: BitReader_ReadBits(category) then one bit; category c = byte c >> 3, bit 0x80 >> (c & 7)); of the generic jobs none sets a bit of 32..39 (byte 4 = 0), and only jobs 160, 161 and 164 set 35 (and 160 / 161 also 36); the stock items use categories 0..34 (1..18 weapons, 19 shields, 20..31 headgear, body armour and accessories, 32 shuriken, 33 bombs, 34 chemist items); no stock item uses 35..39.

## Notes

A new category of 32 or more therefore draws with type 21 (no attack motion) unless its type is set another way.

## Open questions

? how exe.battle.weapon_hit_sound_cues is indexed (by animation type, likely, from its 32 entries).
