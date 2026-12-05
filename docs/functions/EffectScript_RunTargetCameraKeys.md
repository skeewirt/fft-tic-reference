# EffectScript_RunTargetCameraKeys

- **Address:** `0x140383BFC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunTargetCameraKeys(short frame)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** EffectCamera_FindTargetTimelineKey, EffectCamera_SetAnglesTarget, EffectCamera_SetFocusTarget, EffectCamera_SetVector

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the camera toward the per-target timeline's next keys for its three channels.

## Behavior

- V: for channels 1, 2 and 4 (skipped while dword_143C51C6C / dword_143C51C98 / dword_143C51CA4 is set) it asks EffectCamera_FindTargetTimelineKey and passes the key's values, its mask and the frames left to EffectCamera_SetAnglesTarget, EffectCamera_SetFocusTarget and EffectCamera_SetVector.

## State touched

- Calls: [EffectCamera_FindTargetTimelineKey](EffectCamera_FindTargetTimelineKey.md), [EffectCamera_SetAnglesTarget](EffectCamera_SetAnglesTarget.md), [EffectCamera_SetFocusTarget](EffectCamera_SetFocusTarget.md), [EffectCamera_SetVector](EffectCamera_SetVector.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)

## Notes

Name is ours (was sub_140383BFC).

## Open questions

None recorded.
