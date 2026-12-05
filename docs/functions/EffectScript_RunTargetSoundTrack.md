# EffectScript_RunTargetSoundTrack

- **Address:** `0x14031CF90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunTargetSoundTrack(SoundTrack *track, short *step, short *left)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** EffectSound_PickSlotValue, SoundCue_Play

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs one sound track of the per-target timeline's lead-in or closing for one frame.

## Behavior

- V: the track is 30 bytes of section 7 (g_EffectCameraBlock) (lead-in at +3370 + 30 n, closing at +3460 + 30 n): u16 frames per step at +0 (9), a value per step at +18 (9 bytes), byte +27 unread, the step count at +28 (s16).
- V: while *step is below the count: when *left is 0 it starts step *step (*left = its frames); a value above 1 plays EffectSound_PickSlotValue(value - 2) through SoundCue_Play(picked + dword_14114B124 - 1) when the pick is not 0. *left - 1 every call.
- V: the main timeline's sound tracks (EffectScript_OpRunTimeline) are the same with 17 steps in 54 bytes (+0 frames, +34 values, +51 unread, +52 count).

## State touched

- Calls: [EffectSound_PickSlotValue](EffectSound_PickSlotValue.md), [SoundCue_Play](SoundCue_Play.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031CF90).

## Open questions

None recorded.
