# SceneUnit_LandWeaponStrike

- **Address:** `0x1401FAEE8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void SceneUnit_LandWeaponStrike(void *attackerScene, void *targetScene)`
- **Callers:** EffectSequence_ProjectileFlight, EffectSequence_ItemFlight
- **Callees:** SceneUnit_PlayWeaponSound, Unit_ReactionVoiceAllowed, sub_14026A7B8, SceneObject_FindBySlot, ResultLabel_QueueFromUnit, EffectSequence_AddWeaponHit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

A shot or thrown thing reaches its target: the blow's sound, the target's reaction, its result label and the hit effect.

## Behavior

- V: does nothing when either scene object is null.
- V: calls SceneUnit_PlayWeaponSound(attacker, 1), Unit_ReactionVoiceAllowed(attacker, target, 5), sub_14026A7B8 (the target's reaction motion) with its answer, ResultLabel_QueueFromUnit for the target and EffectSequence_AddWeaponHit(attacker).
- V (seen live 2026-12-23): at the end of a flight that the target dodged the label read 'Evaded!' and the hit effect still showed.

## State touched

- Calls: [SceneUnit_PlayWeaponSound](SceneUnit_PlayWeaponSound.md), [Unit_ReactionVoiceAllowed](Unit_ReactionVoiceAllowed.md), [sub_14026A7B8](sub_14026A7B8.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ResultLabel_QueueFromUnit](ResultLabel_QueueFromUnit.md), [EffectSequence_AddWeaponHit](EffectSequence_AddWeaponHit.md)

## Referenced by

- Called by: [EffectSequence_ProjectileFlight](EffectSequence_ProjectileFlight.md)

## Notes

Name is ours (was sub_1401FAEE8). The damage itself was worked out before the motion started; this is what shows it.

## Open questions

None recorded.
