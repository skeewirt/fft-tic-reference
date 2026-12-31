# BattleAnim_PickProjectile

- **Address:** `0x1401FAD94`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAnim_PickProjectile(void *obj)`
- **Callers:** sub_14026B310, sub_14026BC60
- **Callees:** sub_1401FAAC8, EffectSequence_AddProjectile

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses the projectile of a throw motion by the effect word.

## Behavior

- V: word 148 (Throw Stone): projectile 6 (the stone); 382 or 368..393 (Throw item): 16; else tbl_ProjectileEffectKinds[obj +0x152] (the held weapon's animation type; stock: 11 -> effect kind 3, 12 -> 1, the rest 0); then EffectSequence_AddProjectile with that effect kind.

## State touched

- Calls: [EffectSequence_AddProjectile](EffectSequence_AddProjectile.md)

## Referenced by

- Called by: [EquipSprite_BuildPieces](EquipSprite_BuildPieces.md), [SceneUnit_StepSequence](SceneUnit_StepSequence.md)
- Observed behaviours: [TheOverhandThrowSharesItsPosesWithTheClothAttack](../behaviors/TheOverhandThrowSharesItsPosesWithTheClothAttack.md), [ThrownAndShotThingsFly](../behaviors/ThrownAndShotThingsFly.md)

## Notes

One of the equality tests on stock ids (the effect word of a stock ability): an id not tested gets the weapon-kind projectile.

## Open questions

None recorded.
