# EffectScript_OpRunTargetTimeline

- **Address:** `0x14031D010`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpRunTargetTimeline(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x29)
- **Callees:** EffectScript_RunTargetEmitterTrack, EffectScript_RunTargetScreenFade, EffectScript_RunTargetCasterFade, EffectScript_RunTargetUnitsFade, EffectScript_RunTargetMapLightFade, EffectScript_RunTargetSoundTrack, EffectScriptCtx_Alloc, SceneObject_FindBySlot, Unit_ReactionVoiceAllowed, sub_14026A540, EffectScript_RunTargetCameraKeys

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x29: one frame of the per-target timeline: lead-in tracks, one child script per target at a fixed spacing, then the closing tracks.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: g_EffectCameraBlock (section 7, format EffectTimeline) holds the timing words +2 (closing frames), +4 (lead-in frames), +6 (frames between targets) and +10 (one target's run, the main timeline's length); the frame counter is ctx +44 (counted while dword_1407B0758 flag 4 is set and pause flag 8 is not); while paused it still runs the lead-in and closing tracks of the first kind but starts no child script.
- V: below the lead-in it runs the five lead-in tracks (EffectScript_RunTargetEmitterTrack on header words 1045 + 64 n), EffectScript_RunTargetScreenFade / EffectScript_RunTargetCasterFade (only when qword_141873144's low word is 0, with the unit slot in its byte 4) / EffectScript_RunTargetUnitsFade / EffectScript_RunTargetMapLightFade and three EffectScript_RunTargetSoundTrack tracks; with header byte flag 0x20 (g_EffectSection6) it also sets dword_141856714 from a nibble per frame of g_EffectSection5 (values 1..9).
- V: after the lead-in, every +6 frames, while ctx +48 is below the target count (word_141873080), it starts a child script at the word at instruction +2 (EffectScriptCtx_Alloc) with the target index in the child's +42, and plays the target's reaction voice (Unit_ReactionVoiceAllowed, sub_14026A540) when both the caster's and the target's scene objects exist.
- V: from +4 + +10 + +6 x (targets - 1) on (the last target's run has ended; EffectScript_OpJumpAfterTargets adds the +2 closing frames to that) it runs the five closing tracks (words 1365 + 64 n), the closing colour tracks at +4450 / +4650 / +4850 / +5050 and sound tracks at +3460 / +3490 / +3520; then EffectScript_RunTargetCameraKeys(frame) in every unpaused frame.
- V: the child script started per target runs the main timeline (its own opcode 40 instruction), so a target's run uses the main timeline's tracks and length (+10).
- V: instruction length 4 bytes.
- V (2026-12-26): when the request names an element (its byte +3) the distance between two targets is 100 frames, or the byte +4 of the effect's sixth section, instead of the block's +6. With a distance of 0 all targets start in one frame.
- V (2026-12-26): while the lead-in, the 16 targets' scripts or the closing run, the effect's own script keeps its context, so 16 targets' scripts at a time are one more than there are contexts for (behaviour AnEffectsMemoryIsForSixteenTargets).
- V (2026-12-26): in its context: +44 the frames it has run (a word with a sign), +46 the frames to the next target's start, +48 that target's place. The closing begins at +4 + word +6 x (targets - 1) + word +10 of the timeline; the count is compared as a signed 16-bit number, so an effect whose sum is over 32,767 never comes to its closing.
- V (2026-12-26): the effect's speed by frame (section 5) is read at +44 / 2 without a test of the end: 300 bytes are the per-target timeline's, 600 frames; the main timeline's start behind them.
- V (2026-12-26): the distance between two targets (word +6) is 0 to 171 frames in the 197 effects looked at, more than 12 in 164 of them. 30 frames pass in a second at normal speed (seen live, effect 200).

## State touched

- Calls: [EffectScript_RunTargetEmitterTrack](EffectScript_RunTargetEmitterTrack.md), [EffectScript_RunTargetScreenFade](EffectScript_RunTargetScreenFade.md), [EffectScript_RunTargetCasterFade](EffectScript_RunTargetCasterFade.md), [EffectScript_RunTargetUnitsFade](EffectScript_RunTargetUnitsFade.md), [EffectScript_RunTargetMapLightFade](EffectScript_RunTargetMapLightFade.md), [EffectScript_RunTargetSoundTrack](EffectScript_RunTargetSoundTrack.md), [EffectScriptCtx_Alloc](EffectScriptCtx_Alloc.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [Unit_ReactionVoiceAllowed](Unit_ReactionVoiceAllowed.md), [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md)

## Referenced by

- Observed behaviours: [AnEffectsMemoryIsForSixteenTargets](../behaviors/AnEffectsMemoryIsForSixteenTargets.md), [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031D010).

## Open questions

None recorded.
