# SceneUnit_BuildStrikeRecord

- **Address:** `0x1401FAAC8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_BuildStrikeRecord(const void *scene, unsigned short *record)`
- **Callers:** BattleAnim_PickProjectile, EffectSequence_AddWeaponHit
- **Callees:** SceneObject_FindByUnitIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the 234-byte record a strike's or projectile's effect sequence entry is made from: who strikes, whom, with what result, with which item.

## Behavior

- V: +0 the target count (scene object byte +425), +200 the attacker's slot (scene +8), +232 the action's item word (scene +456).
- V: each target (unit indices from scene +426, found with SceneObject_FindByUnitIndex) takes 12 bytes of the record from +4: a zero word at +0, its slot (scene +8) at +4 and a result kind at +5, from its unit record's result byte +448: 1..4 give 3; 5, 6, 7, 8, 11 and 13 give 4; 10 gives 5; any other gives 6 when bit 4 of unit byte +464 is set, else 1 or 0 by whether unit byte +447 is set.
- V: with no target the word at +4 is 1 and the words at +8, +10 and +12 are the battle cursor's x, layer and y (g_BattleCursorTileX, g_BattleCursorLayer, g_BattleCursorTileY).
- V (2026-12-26): the targets are first copied to a list of 16 on the stack, with the count of the result record as the only bound. The record is an EffectRequest.

## State touched

- Calls: [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md)
- Writes: [EffectRequest.targets](../structs/EffectRequest.md#targets), [EffectRequest.target_count](../structs/EffectRequest.md#target_count)

## Referenced by

- Observed behaviours: [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)

## Notes

Name is ours (was sub_1401FAAC8). EffectSequence_AddProjectile copies the record's parts into the entry.

## Open questions

? which result codes 0..11 of the unit record each kind stands for (the kinds choose the hit effect in EffectSequence_AddWeaponHit).
