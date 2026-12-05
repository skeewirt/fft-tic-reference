# EffectScript_RunTargetEmitterTrack

- **Address:** `0x14031C964`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char EffectScript_RunTargetEmitterTrack(EffectScriptCtx *ctx, EmitterTrack *track, short *phase, short *left, short *age)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** EffectScript_StartTargetPhase, EffectEmitter_Spawn

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one emitter track of the per-target timeline's lead-in or closing for one frame: starts its phases in turn and spawns the running phase's emitter.

## Behavior

- V: the track is 128 bytes of section 7 (g_EffectCameraBlock) (lead-in tracks at +2090 + 128 n, closing tracks at +2730 + 128 n): u16 start frames at +0 (25), the emitter + 1 of phase p at +50 + p (0 = none), the phase word of phase p at +76 + 2 p, and the last phase index at +126 (s16).
- V: while the index *phase is at most the last phase index and *left is 0 (and the step flags allow: not paused, dword_1407B0758 bit 0), it starts phase *phase: EffectScript_StartTargetPhase(phase word, ...), *left = start[p + 1] - start[p], *age = 0, *phase + 1. So phases 0..last run, and start[last + 1] is read.
- V: with an emitter set, a phase word with bits 0..2 = 0 spawns it every frame (EffectEmitter_Spawn(ctx +2, age, emitter - 1, 0)); bits 0..2 = s call the ctx callback slot s - 1 instead (ctx +224 + 8 (s - 1)), setting that slot's state byte (ctx +38 + s - 1) to 3 on the phase's second-to-last frame; *age counts up and *left down while dword_1407B0758 bit 2 is set.

## State touched

- Calls: [EffectScript_StartTargetPhase](EffectScript_StartTargetPhase.md), [EffectEmitter_Spawn](EffectEmitter_Spawn.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031C964). The main timeline's emitter tracks (EffectScript_RunEmitterTracks) share the layout from +12 but never read the last phase index.

## Open questions

None recorded.
