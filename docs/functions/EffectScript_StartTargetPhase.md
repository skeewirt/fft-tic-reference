# EffectScript_StartTargetPhase

- **Address:** `0x14031C674`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_StartTargetPhase(unsigned short word, EffectScriptCtx *ctx, short *phase, int last)`
- **Callers:** EffectScript_RunTargetEmitterTrack
- **Callees:** SceneObject_FindBySlot, ResultLabel_QueueFromUnit, SceneUnit_ApplyStatusVisuals, Unit_ReactionVoiceAllowed, sub_14026A68C, sub_140272A04

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Carries out the phase word of a lead-in or closing emitter phase as it starts, for the caster or every target.

## Behavior

- V: the same bits as EffectScript_StartTimelinePhase, applied to the caster with bit 0x08 and otherwise to every target of the effect unit list (word_141873080 entries whose word +2 is 0): 0x10 result labels, 0x20 status visuals (and reaction voices), 0x40 reactions, bits 8..15 the units' action number, bits 0..2 a callback slot.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ResultLabel_QueueFromUnit](ResultLabel_QueueFromUnit.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md), [Unit_ReactionVoiceAllowed](Unit_ReactionVoiceAllowed.md)

## Referenced by

- Called by: [EffectScript_RunTargetEmitterTrack](EffectScript_RunTargetEmitterTrack.md)

## Notes

Name is ours (was sub_14031C674).

## Open questions

None recorded.
