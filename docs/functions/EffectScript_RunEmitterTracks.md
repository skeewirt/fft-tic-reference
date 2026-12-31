# EffectScript_RunEmitterTracks

- **Address:** `0x14031BC8C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunEmitterTracks(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_OpRunTimeline
- **Callees:** EffectEmitter_Spawn, EffectScript_StartTimelinePhase

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the five emitter tracks of the effect timeline: each track is a list of phases, and the emitter of the running phase is asked to spawn particles.

## Behavior

- V: the tracks are 128 bytes each from section 7 + 8 (g_EffectTimelineTracks); phase k (from 1) starts at track word 1 + k and ends at word 2 + k (frames), byte 53 + k is its emitter + 1 (0 = none), word 39 + k & 7 is its mode, word 39 + k is also handed to EffectScript_StartTimelinePhase when the phase starts.
- V: mode 0 calls EffectEmitter_Spawn(ctx, t, emitter, 0) with t = the frames since the phase began; a mode 1..7 calls the ctx callback slot (ctx +224 + 8 (mode - 1)) instead, with arguments (context index at ctx +2, slot mode - 1, emitter byte - 1, frames elapsed in the phase). A phase whose emitter byte is 0 is skipped before either call; the callback runs every frame while the phase lasts and the slot state byte is set to 1 when the phase starts (EffectScript_StartTimelinePhase). The context has four callback slots (0..3); stock phase words use bits 0..2 = 1..4 only, and values 5..7 index past the context callback/data arrays.
- V: in the per-target tracks EffectScript_RunTargetEmitterTrack sets the slot state byte to 3 on the phase's second-to-last frame; the main timeline runner has no such state-3 write (the context free releases the four data buffers).
- V: the IDA database had this function under a library name (EffectScript_RunEmitterTracks); the body is the effect scheduler.
- V: the phase word is carried out by EffectScript_StartTimelinePhase (result label, status visuals, reaction, the caster, an action number, a callback slot: the bits are on that sheet). The track's last phase index (+126 in the 128-byte layout of EffectScript_RunTargetEmitterTrack, which starts 4 bytes later) is not read: phases go on until the effect ends; in every game effect the track's start frame at index count is at or after the timeline length.

## State touched

- Calls: [EffectEmitter_Spawn](EffectEmitter_Spawn.md), [EffectScript_StartTimelinePhase](EffectScript_StartTimelinePhase.md)

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md)
- Observed behaviours: [EffectRibbonTrails](../behaviors/EffectRibbonTrails.md), [EffectShapesDrawnInCode](../behaviors/EffectShapesDrawnInCode.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was __ld12mul_1, a wrong library match).

## Open questions

None recorded.
