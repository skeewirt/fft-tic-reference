# SceneUnit_PlayWeaponSound

- **Address:** `0x140269554`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_PlayWeaponSound(void *scene, int which)`
- **Callers:** SceneUnit_StepSequence (sequence command 0xFF 0xD4), sub_1401FAEE8 (which = 1)
- **Callees:** Item_GetRecord, SceneObject_FindByUnitIndex, SoundCue_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the sound of the unit's weapon: its swing (which = 0) or the sound of the blow on each target (which = 1).

## Behavior

- V: the weapon kind = byte 5 of the item record of the scene unit's word +0x1C8 & 0x1FF (Item_GetRecord); kind 35 counts as 3, any other kind of 32 or more as 1.
- V: which = 0: SoundCue_Play(tbl_BattleWeaponHitSoundCues[kind + 32] - 1).
- V: which = 1: for each target of the action (+0x1A9 targets, unit indexes from +0x1AA) by the target's result kind (byte +0x1C0 of the record its scene object points to at +0x148): kinds 1, 4, 7, 11 and 13 play cue 47; 5, 6 and 8 nothing; 2, 3 and 10 the cue tbl_BattleWeaponHitSoundCues[kind] - 1; others cue 113 when that record's byte +0x1BF is set, else tbl_BattleWeaponHitSoundCues[kind + 64] - 1.
- V: nothing is played while the scene unit's +0x8F has bit 0x02.

## State touched

- Calls: [Item_GetRecord](Item_GetRecord.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [SoundCue_Play](SoundCue_Play.md)

## Referenced by

- Called by: [SceneUnit_LandWeaponStrike](SceneUnit_LandWeaponStrike.md), [SceneUnit_StepSequence](SceneUnit_StepSequence.md)
- Observed behaviours: [EquipCategory35IsAWiredSwordKind](../behaviors/EquipCategory35IsAWiredSwordKind.md), [SequenceCommandsMoveTheSprite](../behaviors/SequenceCommandsMoveTheSprite.md)
- Reads tables: [BattleWeaponHitSoundCues](../tables/BattleWeaponHitSoundCues.md)

## Notes

Read whole in IDA (2026-12-02); was sub_140269554 (its older sheet guessed an animation selector: it plays sounds only). The stock sword swing plays 0xD4 0 on the swing and 0xD4 1 after its hit (0xDE).

## Open questions

? the target result kinds by name (I: 1 / 4 / 7 a miss or a guard, 2 / 3 a plain hit).
