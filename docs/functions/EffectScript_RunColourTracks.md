# EffectScript_RunColourTracks

- **Address:** `0x14031BE2C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void EffectScript_RunColourTracks(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_OpRunTimeline
- **Callees:** sub_1402F7A90, sub_1402F7C20, sub_1402F5C20, sub_1402F52D8, sub_1402F5428, sub_1402F5B28

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the colour-fade tracks of the effect timeline: palette fades on the screen, the caster and the targets.

## Behavior

- V: four tracks in section 7 + 8: +806 durations (x 8 frames) with +971 mode bytes and +872.. colour offsets, +1006 / +1171, +1206 / +1371, +1406 / +1670; a mode byte with bit 7 starts a fade (sub_1402F7A90, sub_1402F7C20 per target unit, sub_1402F5C20 / sub_1402F5428 for the screen).
- V: third track (g_EffectTimelineTracks: durations at +1206, colours at +1272.., mode bytes at +1371): on a step with bit 7 set, when word_141873080[6n + 2] == 0 the slot is the signed byte renderer +148510 (RefinedVFXTexture colour_fade_slot), or word_141873080[6n + 4] when that is negative; then ClutFade_UnitSlot(mode & 0x7F, duration, slot, r, g, b), with the duration as the file has it (corrected 2027-01-02: only the wait until the track's next step is 8 x duration; the same on the other tracks).
- V: the tracks are colour track 0 the screen and every unit, 1 the caster (only when qword_141873144's low word is 0), 2 the targets, 3 the map's light colours (sub_1402F52D8) (seen live 2026-12-05: with only colour track 0 changed to a step of r g b 31 0 0 (track 3 emptied) the whole battlefield, map and units, turned red while the effect played; on track 2 the same step tinted the target red; the Potion's own track 2 tints it pale blue), laid out as in EffectScript_RunTargetScreenFade (200 bytes) and EffectScript_RunTargetMapLightFade (300 bytes) at section 7 + 814, + 1014, + 1214 and + 1414.

## Referenced by

- Called by: [EffectScript_OpRunTimeline](EffectScript_OpRunTimeline.md)
- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031BE2C).

## Open questions

? what the two colours of colour track 3 light (inferred: ambient and background light of the map).
