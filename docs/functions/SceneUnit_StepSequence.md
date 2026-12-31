# SceneUnit_StepSequence

- **Address:** `0x14026B310`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_StepSequence(void *scene, void *layer, int advance)`
- **Callers:** SceneUnit_UpdateMotion
- **Callees:** SceneUnit_DrawFrame, SceneUnit_MoveAlongFacing, SceneUnit_StartAfterimage, SceneUnit_PlayWeaponSound, SoundCue_Play, BattleAnim_PickProjectile, SceneObject_FindByUnitIndex, SceneObject_FindBySlot, ResultLabel_QueueFromUnit, sub_14026A7B8, sub_14026A440, sub_1401FAC00

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one step of a battle unit's body sequence: carries out every 0xFF command up to the next frame entry, then draws that frame and sets its wait.

## Behavior

- V: the table: the layer's +0x28 for a sequence below 500, the shared tables 0x140CE3278 for 500..563 and 0x140CEAF60 for 600..663 (else nothing); the bytes are table[sequence + 1]; a null pointer ends the step. advance 0 reads again from the frame entry before the position (+6), advance 1 from the position.
- V: a byte other than 0xFF starts a frame entry of two bytes (frame f, wait w): the frame drawn is f + the layer's frame offset (+20) and the wait (+10) is w + the layer's base wait (+18), 1 when the sum is above 256 (only with advance 1); SceneUnit_DrawFrame(scene, layer, frame, sequence), then +6 = the position after the entry, +8 = the frame, +4 = the sequence.
- V: 0xFF c runs command c; its argument bytes follow. Every jump below moves the read position to (the 0xFF byte) + d, d the signed argument: 0xFE = 2 bytes back, the frame entry before the command.
- V: movement programs: 0xC1 k n: +0x93 = k + 2 (g_SceneMovePrograms), +0x98 = n, +0x94 = 0; 0xC0 d: jump while +0x93 is not 0.
- V: shifts of the sprite's offset words: 0xCD / 0xCE / 0xD1 / 0xD2 along the facing by -2 / -1 / +2 / +1 (SceneUnit_MoveAlongFacing); 0xEE a along the facing by a; 0xF0 a across the facing (facing quadrant 0: +0x5C -= a, 0x400: +0x60 += a, 0x800: +0x5C += a, 0xC00: +0x60 -= a; SceneUnit_MoveAlongFacing uses +0x60 -= / +0x5C -= / +0x60 += / +0x5C += for the same quadrants); 0xCB / 0xCC / 0xCF / 0xD0 add -2 / -1 / +2 / +1 to +0x5E; 0xEF a adds a to +0x5E; 0xFA a b c = 0xF0 a, +0x5E += b, along the facing by c; 0xF9 a b adds a to +0x64 and b to +0x66.
- V: flow: 0xFD d jumps; 0xFC d n loops with the layer's counter (+22): at 0 it sets the counter to n and jumps, else it counts down and jumps while the count is not 0 (the part before it runs n + 1 times); 0xDD n calls sequence n of the same table (the caller's sequence and the position after the argument kept at the layer's +14 / +16) and 0xDC returns there; 0xD5 starts the sequence over (+12 += 1); 0xC6 d jumps while dword_140D3A844 is 0; 0xD3 d jumps while g_ActionEffectBusy is 1 (the effect's data loading), 0xD6 d while it is not 0 (loading or playing); 0xFE and 0xFF end: for a sequence below 500 the standing frame of the sprite's kind (tbl_SpriteMotionByKind for an odd sequence, the row at 0x140673840 for an even one), the offsets +0x5C..+0x60 cleared, the wait 0, and the step returns without moving the position.
- V: timing: 0xDB a sets the base wait (+18) to a; 0xD8 a sets the frame offset (+20) to a (both signed).
- V: the action: 0xDE applies the hit to each target of the action (sub_14026A7B8, sub_14026A440, the result label, sub_1401FAC00) when the ability word +0x1BC is 0, 358, 367, 138..145, 213..215 or 394..413 and the target count +0x1A9 is not 0, outside battle state 52; 0xD4 a plays a weapon sound (SceneUnit_PlayWeaponSound); 0xF6 a plays sound cue a - 1 unless +0x8F has bit 0x02; 0xD9 calls BattleAnim_PickProjectile and skips two bytes.
- V: layers and drawing: 0xF2 a b starts layer a on its sequence b (its state +0 = 1, +4 = b, +6 = 0, +10 = 1, +18 / +20 / +22 = 0); 0xE2 a sets the order row +0x1A; 0xBF starts the afterimage trail (SceneUnit_StartAfterimage), 0xBE ends it (+0x380 = 0); 0xEB / 0xEC flip bit 4 / 2 of the layer's word +24; 0xE5 a b sets the angle of the body's piece list (layer +0x40, list +12) to b x 256 + a and 0xDF sets it to 0 (SceneUnit_DrawFrame writes that angle from the frame's own record at every frame it draws).
- V: other state: 0xE0 / 0xE1 set the byte +0x318 to 1 / 0; 0xC3 / 0xC5 set the byte +0x360 to 0 / 1; 0xC4 a b copy a and b to +0x362 / +0x363.
- V: commands that do nothing but skip their arguments: 0xC2, 0xDA (none); 0xCA, 0xD7, 0xE3, 0xE4, 0xE9, 0xED, 0xF3, 0xF4, 0xF5 (one byte); 0xC7, 0xC8, 0xC9, 0xE6, 0xE7, 0xE8, 0xEA, 0xF1, 0xF8, 0xFB (two); 0xF7 (three). A command below 0xBE does nothing and takes no argument.
- V (seen live 2026-11-30 .. 12-02, sequences written for tests and the stock Jump landing): 0xC1 with programs 3, 5, 8, 12, 13, 16 and 17, 0xC0 0xFE, 0xBF / 0xBE, 0xCD, 0xD1, 0xD4 0 / 1, 0xDE, 0xD6 0xFE, 0xE2, 0xF2 and 0xFA did what is written above (record SequenceCommandsMoveTheSprite).
- V: the motion argument of SceneUnit_DrawFrame (call at 0x14026BAC1) comes from SpriteMotionByKind (row 0 at 0x14026BAA3 when the request mask hits the sprite's flag, row 1 at 0x14026BA8A otherwise), indexed by the frame kind of the look (SpriteLookAttributes byte +0).

## State touched

- Calls: [SceneUnit_DrawFrame](SceneUnit_DrawFrame.md), [SceneUnit_MoveAlongFacing](SceneUnit_MoveAlongFacing.md), [SceneUnit_StartAfterimage](SceneUnit_StartAfterimage.md), [SceneUnit_PlayWeaponSound](SceneUnit_PlayWeaponSound.md), [SoundCue_Play](SoundCue_Play.md), [BattleAnim_PickProjectile](BattleAnim_PickProjectile.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ResultLabel_QueueFromUnit](ResultLabel_QueueFromUnit.md), [sub_14026A7B8](sub_14026A7B8.md)

## Referenced by

- Called by: [SceneUnit_UpdateMotion](SceneUnit_UpdateMotion.md)
- Observed behaviours: [AnAttackRunsTurnStandingThenOneSwingSequence](../behaviors/AnAttackRunsTurnStandingThenOneSwingSequence.md), [EventSpritesDrawOnAnyUnit](../behaviors/EventSpritesDrawOnAnyUnit.md), [GenericSheetsHaveFewUnusedPoses](../behaviors/GenericSheetsHaveFewUnusedPoses.md), [MonsterSheetsShareOneFrameLayout](../behaviors/MonsterSheetsShareOneFrameLayout.md), [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md), [TheOverhandThrowSharesItsPosesWithTheClothAttack](../behaviors/TheOverhandThrowSharesItsPosesWithTheClothAttack.md), [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Notes

Read whole in IDA (2026-12-02); named earlier. The command byte is dispatched by a chain of subtractions, so the command numbers above are not constants in the code. Offsets of `scene` are the scene unit's; `layer` is one of its four 72-byte layer states (the body at +0x1F8). The words +0x5C / +0x5E / +0x60 are the offsets the sprite is drawn at: +0x5C and +0x60 the two ground axes (which one is along the facing depends on the facing quadrant, see 0xF0 above), +0x5E the height (I: negative = up, as the position's height). Every call read (SceneUnit_UpdateMotion, SceneUnit_BuildFromQueueEntry) passes the body layer (+0x1F8); layers 1..3 are stepped by EquipSprite_BuildPieces, where 0xFE and 0xFF differ. 0x363 is the second byte 0xC4 writes (a two-step loop from +0x362). The stock sword swing holds its wind-up frame with 0xD3 0xFE and its last frame with 0xD6 0xFE.

## Open questions

? what +0x64 / +0x66, +0x318, +0x360..+0x363 and the layer's +12 and +24 bits do on screen; ? the flag dword_140D3A844 (written by the battle's action tasks); ? which sequences use 0xF9, 0xEB / 0xEC, 0xE5, 0xFC, 0xDD.
