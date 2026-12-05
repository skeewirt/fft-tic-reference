# EffectScript_RunTargetUnitsFade

- **Address:** `0x14031CCF0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunTargetUnitsFade(ColourTrack *track, short *step, short *left)`
- **Callers:** EffectScript_OpRunTargetTimeline
- **Callees:** ClutFade_UnitSlot

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the per-target timeline's colour track 2 (the targets) for one frame.

## Behavior

- V: the 200-byte colour track layout (EffectScript_RunTargetScreenFade); a step with bit 7 calls ClutFade_UnitSlot(mode & 0x7F, duration, slot, r, g, b) for every target of the effect unit list (word_141873080: count, 12-byte entries) whose word +2 is 0, with the slot byte of the entry.

## State touched

- Calls: [ClutFade_UnitSlot](ClutFade_UnitSlot.md)

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031CCF0). Lead-in track at +3950, closing at +4850.

## Open questions

None recorded.
