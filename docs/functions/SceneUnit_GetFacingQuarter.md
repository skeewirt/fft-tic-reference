# SceneUnit_GetFacingQuarter

- **Address:** `0x140272AA8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int SceneUnit_GetFacingQuarter(int16 slot)`
- **Callers:** EffectEmitter_Spawn, EffectObject_InitMotion, EffectCb_RibbonBurst8x8, EffectCb_RibbonBurst4x16, EffectCb_RibbonBurstWithHeads, EffectCb_ParticleEmitterSpawner, EventScript_Run
- **Callees:** SceneObject_FindBySlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the way a scene unit faces as a number from 0 to 3, by its drawing slot.

## Behavior

- V: finds the unit with SceneObject_FindBySlot and returns its word +0x7C (SceneUnitSlot facing, 1024 per quarter) divided by 1024, the remainder of 4: 0 = -y, 1 = -x, 2 = +y, 3 = +x.
- V: -1 when no unit has the slot.
- V: the division goes toward 0, so a negative word would give a negative answer; the effect code adds 1 and keeps two bits, which makes -1 and 3 the same there: no turn.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md)

## Referenced by

- Called by: [EffectCb_ParticleEmitterSpawner](EffectCb_ParticleEmitterSpawner.md), [EffectCb_RibbonBurst4x16](EffectCb_RibbonBurst4x16.md), [EffectCb_RibbonBurst8x8](EffectCb_RibbonBurst8x8.md), [EffectCb_RibbonBurstWithHeads](EffectCb_RibbonBurstWithHeads.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectObject_InitMotion](EffectObject_InitMotion.md)

## Notes

Name is ours (was sub_140272AA8).

## Open questions

None recorded.
