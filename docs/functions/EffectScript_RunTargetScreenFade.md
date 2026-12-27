# EffectScript_RunTargetScreenFade

- **Address:** `0x14031CAF0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunTargetScreenFade(ColourTrack *track, short *step, short *left)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** sub_1402F7A90, ClutFade_UnitSlot, sub_1402F5C20

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the per-target timeline's colour track 0 (the screen and every unit) for one frame.

## Behavior

- V: a colour track is 200 bytes of section 7 (g_EffectCameraBlock): u16 durations at +0 (33; a step lasts 8 x duration frames, 1 for 0), signed r g b per step at +66 + 3 s, a mode byte per step at +165 + s (bit 7 starts a fade with mode & 0x7F), the count at +198; steps 0..count - 2 run (the last row ends the track).
- V: on a step with bit 7: sub_1402F7A90(mode, duration, r, g, b) (ClutFade_SetTarget for the screen), ClutFade_UnitSlot for each slot in byte_141873150 (count byte_141873082), and, unless dword_140D3A830 bit 1, sub_1402F5C20(mode, duration, 4 r, 4 g, 4 b).
- V (seen live 2026-12-05, an effect whose script runs its target through opcode 0x29, with 90 lead-in and 90 closing frames): a lead-in colour track 0 step to r g b 31 0 0 turned the map and the other units red while the caster was still in its casting pose, and a closing colour track 0 step to r g b 0 0 31 turned them blue after the action; in both the caster, who was also the only target, kept its own colours.
- V (2026-12-26): the units an effect is not aimed at come from the request, a number (+2) and up to 16 drawing slots in bytes (+0xD0); BattleAct_SetupEffect looks for them in slots 0 to 15 only. The number is 0 when all of those are targets.

## State touched

- Calls: [ClutFade_UnitSlot](ClutFade_UnitSlot.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031CAF0). Lead-in track at +3550, closing at +4450.

## Open questions

? which units byte_141873150 lists (the caster and target kept their colours in the test below).
