# EffectScript_StartTimelinePhase

- **Address:** `0x14031BA38`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_StartTimelinePhase(unsigned short word, unsigned char target, EffectScriptCtx *ctx)`
- **Callers:** EffectScript_RunEmitterTracks
- **Callees:** SceneObject_FindBySlot, ResultLabel_QueueFromUnit, SceneUnit_ApplyStatusVisuals, Unit_ReactionVoiceAllowed, sub_14026A68C, BattleAct_GetActorObject, sub_14026A7B8, sub_140272A04

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Carries out the phase word of an emitter phase of the main timeline as it starts: the result label, status visuals and reaction of the target or the caster, an action number for that unit, and a callback slot.

## Behavior

- V: the unit is the target ctx +42 indexes in the effect unit list (word_141873080; none when its word +2 is set), or the caster (byte 4 of qword_141873144 when its low word is 0) with bit 0x08.
- V: bit 0x10 queues the unit's result label (ResultLabel_QueueFromUnit: the damage or healing number); bit 0x20 applies its status visuals (SceneUnit_ApplyStatusVisuals) and plays the reaction voice when Unit_ReactionVoiceAllowed allows; bit 0x40 the reaction (Unit_ReactionVoiceAllowed, sub_14026A7B8).
- V: bits 8..15, when not 0, go to sub_140272A04(unit, value), which stores value + 1 in the unit's scene object word arg1; bits 0..2 = s attach effect callback slot s - 1 (ctx +224 + 8 (s - 1) = qword_1411A37E8[s - 1], its state byte ctx +38 + s - 1 = 1).
- V (seen live 2026-12-05): moving the Potion's phase with word 48 (bits 0x10 and 0x20) from frame 34 to frame 90 of its main timeline made the ability's status label show about two seconds after the sparkles instead of during them.
- V (2026-12-26): bit 0x40 calls sub_14026A7B8: how the unit takes the hit.

## State touched

- Calls: [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ResultLabel_QueueFromUnit](ResultLabel_QueueFromUnit.md), [SceneUnit_ApplyStatusVisuals](SceneUnit_ApplyStatusVisuals.md), [Unit_ReactionVoiceAllowed](Unit_ReactionVoiceAllowed.md), [BattleAct_GetActorObject](BattleAct_GetActorObject.md), [sub_14026A7B8](sub_14026A7B8.md)

## Referenced by

- Called by: [EffectScript_RunEmitterTracks](EffectScript_RunEmitterTracks.md)
- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md), [EffectShapesDrawnInCode](../behaviors/EffectShapesDrawnInCode.md)

## Notes

Name is ours (was sub_14031BA38). Bit 0x80 is read by neither phase-start function. The context has four callback slots (state bytes +38..+41, function pointers +224..+255, data pointers +256..+287); stock effects use slots 0..3. A phase word with s = 5..7 writes past these arrays (s = 5 lands on ctx +256, the first data pointer).

## Open questions

? what the unit's arg1 word (bits 8..15 + 1) starts (an animation of the unit: inferred).
