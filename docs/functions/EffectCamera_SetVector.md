# EffectCamera_SetVector

- **Address:** `0x1403823F0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void __fastcall EffectCamera_SetVector(__int16 mask, __int64 unused, int frames, int *vec)`
- **Callers:** EffectScript_OpRunTimeline, EffectSequence_HitFlashSprites (three calls), EffectScript_RunTargetCameraKeys
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the zoom the effect camera shall end at (a scale in x, y and z, 4096 = 1), from a camera key, by bits 5..8 of the key's mask.

## Behavior

- V: the mode is `mode & 0x1E0`. Modes 0, 64, 128, 320 and 384 copy the 16 bytes at `vec` to `xmmword_143C51D00` (no null check): the zoom itself.
- V: mode 192: the zoom now + the key: starts from the 16 bytes at `g_CharaRenderer + 147660` and, when `vec` is not null, adds the three dwords at `vec`; mode 256 does the same starting from `xmmword_143C51D20`, the zoom when the effect began. Other modes change nothing.
- V: for every handled mode it stores the frames in `dword_143C51CE8`, the movement (`mask & 0x1E00`) in `dword_143C51CA4` and zero in the frame counter `dword_143C51CEC`; EffectCamera_Step reads them.
- V: that the vector is the zoom: it goes to the renderer's +147548 / +147660, which the battle camera's own zoom moves to 3072, 4096 and 8192 (sub_140200CC0).
- I: the second argument is not used (rests on the pseudocode; the database over-declares the signature).

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md), [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md), [EffectSequence_HitFlashSprites](EffectSequence_HitFlashSprites.md)

## Notes

V: whole body read. The name is ours; it was chosen before the meaning of the vector was known.

## Open questions

None recorded.
