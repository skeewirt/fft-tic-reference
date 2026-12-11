# CharaRenderer_UpdatePostEffects

- **Address:** `0x1400D4EC8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CharaRenderer_UpdatePostEffects(void *renderer, void *timer)`
- **Callers:** sub_1400B57FC (0x1400B59B8)
- **Callees:** PostEffectDof_LoadRow, PostEffectDepthLut_Step, PostEffectGlare_Step, sub_1400D2070, sub_1400D2124, sub_1400D2230, sub_1400D2414

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Per-frame driver of the renderer's post-effect transitions: depth of field, glare and depth lookup are each advanced by their own step function.

## Behavior

- V: ticks the depth-of-field block first (0x1400D5009..0x1400D5018), then the glare block with PostEffectGlare_Step (0x1400D5023), then the depth-lookup block with PostEffectDepthLut_Step on renderer +0x1020 (0x1400D5028..0x1400D5032).
- V: the three blocks have the same shape: current values, start values, target values, an elapsed float and a duration float (a negative duration = no transition running).

## State touched

- Calls: [PostEffectDof_LoadRow](PostEffectDof_LoadRow.md), [PostEffectDepthLut_Step](PostEffectDepthLut_Step.md), [PostEffectGlare_Step](PostEffectGlare_Step.md)

## Notes

Name is ours (IDB: sub_1400D4EC8). The colour-lookup block (sub_1400D2414) is advanced from here too.

## Open questions

None recorded.
