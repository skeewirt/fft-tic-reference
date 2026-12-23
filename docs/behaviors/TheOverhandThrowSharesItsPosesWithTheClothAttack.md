# TheOverhandThrowSharesItsPosesWithTheClothAttack

- **Kind:** observed behaviour
- **Scope:** engine (battle sprites, attack motions of human bodies)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SceneUnit_StepSequence](../functions/SceneUnit_StepSequence.md), [BattleAnim_PickProjectile](../functions/BattleAnim_PickProjectile.md), [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every human body kind has an overhand throw, motion 76 (body sequences 152 from the front, 153 from behind), which the Throw command plays; it goes through the same body poses as the cloth attack and the level sword swing, and the weapon layer is not started, so the hand is empty.

## Behavior

- V (data, 2026-12-23): in battle_type1..4_seq.bin sequences 152 and 153 hold one 0xFF 0xD9 (BattleAnim_PickProjectile) each, 18 ticks after the start for types 1 and 2 and 20 for types 3 and 4; both views have the same layout, so a turn of the camera can keep the position.
- V (data, 2026-12-23): the poses before the launch are those of sequences 130 / 131 (the level sword swing) and, in types 1 and 3, of 240 / 241 (the level cloth attack): 86, 84, 85, 87, 89 from the front in type 1. In types 2 and 4 sequences 238..243 are empty (0xFF 0xFF): those bodies have no cloth attack.
- V (data, 2026-12-23): the weapon layer's sequences 2 / 3 (the level swing) of battle_wep1_seq.bin and battle_wep2_seq.bin change frame at the same ticks as the body up to the launch.
- V (code): 0xFF 0xD6 n goes back n bytes while g_ActionEffectBusy is not 0, and the action itself ends only when it is 0 and the body's sequence (120 and up) is over, so an effect sequence entry that stays alive keeps the action open (BattleAct's end step, sub_14020CC50).
- V (seen live 2026-12-23): body and weapon sequences count one tick a frame at 60 frames a second, and so do the effect sequence entries.

## Notes

Our name.

## Open questions

? whether the monsters' sequence files have a throw of their own (their sequence 152 is another motion or missing).
