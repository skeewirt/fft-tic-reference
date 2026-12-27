# EffectCamera_FindTargetTimelineKey

- **Address:** `0x1403838F4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool EffectCamera_FindTargetTimelineKey(short frame, unsigned short channel, int *key, int *key_frame)`
- **Callers:** EffectScript_RunTargetCameraKeys
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the next camera key of the per-target timeline that sets a camera channel: in the lead-in keys, in the main timeline's keys repeated per target, or in the closing keys.

## Behavior

- V: lead-in keys in section 7 (g_EffectCameraBlock): frames at +5350 (21), rotation +5392, focus +5518, vector +5644 (6 bytes a key), masks +5770, the last index +5812; closing keys: +5814, +5856, +5982, +6108, +6234, last index +6276.
- V: below the lead-in (+4) it searches the lead-in keys (result key + 0); then, while targets remain, the main timeline's keys within one spacing (+6) of the current target's run (key + 0x10000, frame offset by +4 + spacing x target); in the last target's run the main timeline's keys up to +10; after that the closing keys (key + 0x20000).
- V: EffectNxd_LoadRow sets both last indexes to -1 when the effect's RefinedVFXCameraControl row has byte +14 set, zeroes the lead-in and closing rotations by its bytes +15..+17 and adds its words +8..+12 to their focus points.
- V (2026-12-26): the answer is target << 16 | frame, made by adding distance + 0x10000 for each target: a frame over 65,535 carries into the target.

## Referenced by

- Called by: [EffectScript_RunTargetCameraKeys](EffectScript_RunTargetCameraKeys.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_1403838F4).

## Open questions

None recorded.
