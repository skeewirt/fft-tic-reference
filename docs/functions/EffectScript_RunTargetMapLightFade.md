# EffectScript_RunTargetMapLightFade

- **Address:** `0x14031CE20`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunTargetMapLightFade(MapColourTrack *track, short *step, short *left)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** sub_1402F52D8, sub_1402F5B28, sub_1402F5428, sub_1402F5C20

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the per-target timeline's colour track 3 (the map's light colours) for one frame.

## Behavior

- V: the track is 300 bytes of section 7 (g_EffectCameraBlock): u16 durations at +0 (33), signed r g b per step at +66 + 3 s, unsigned r2 g2 b2 per step at +165 + 3 s, a mode byte per step at +264 + s, byte +297 unread, the count at +298.
- V: a step with bit 7 clear hands the six colour bytes and the duration to sub_1402F52D8, which moves the map's light colour pair (and sub_1402F5B28 when dword_140D3A830 bit 1); with bit 7 set it calls sub_1402F5428(mode, duration, 2 r, 2 g, 2 b) (and sub_1402F5C20 when dword_140D3A830 bit 1).

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031CE20). Lead-in track at +4150, closing at +5050.

## Open questions

? what the two colours of sub_1402F52D8 light (the map's ambient and background light: inferred from MapBlock_RunCommand's pair).
