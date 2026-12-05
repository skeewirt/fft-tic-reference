# EffectCamera_FindTimelineKey

- **Address:** `0x14038387C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `bool EffectCamera_FindTimelineKey(short frame, unsigned short channel, int *key, int *key_frame)`
- **Callers:** EffectScript_OpRunTimeline
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the next camera key of the main timeline after a frame that sets a camera channel.

## Behavior

- V: the main timeline's camera keys are in section 7 (g_EffectCameraBlock): s16 key frames at +1714 (17), rotation x y z at +1748 + 6 k, focus x y z at +1850 + 6 k, vector x y z at +1952 + 6 k, a mask per key at +2054 + 2 k, the last key index at +2088 (s16, -1 = none).
- V: returns 0 when frame is at or past the timeline length (+10) or there are no keys; else the first key whose frame is above frame and whose mask has the channel bit (1 rotation, 2 focus, 4 vector), with its index and frame.
- V (seen live 2026-12-05): the Potion's keys zoom the camera in on the target while the effect plays; with no keys the camera stays where it is.

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14038387C).

## Open questions

None recorded.
