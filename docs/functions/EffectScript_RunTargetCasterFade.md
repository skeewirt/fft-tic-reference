# EffectScript_RunTargetCasterFade

- **Address:** `0x14031CC38`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunTargetCasterFade(ColourTrack *track, short *step, short *left, int caster)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** ClutFade_UnitSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the per-target timeline's colour track 1 (the caster) for one frame.

## Behavior

- V: the 200-byte colour track layout (EffectScript_RunTargetScreenFade); a step with bit 7 calls ClutFade_UnitSlot(mode & 0x7F, duration, caster, r, g, b).
- V: EffectScript_OpRunTargetTimeline calls it only when the low word of qword_141873144 is 0, with the caster's unit slot from its byte 4.

## State touched

- Calls: [ClutFade_UnitSlot](ClutFade_UnitSlot.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031CC38). Lead-in track at +3750, closing at +4650.

## Open questions

None recorded.
