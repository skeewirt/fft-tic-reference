# GlareChain_Rebuild

- **Address:** `0x1400D1CB8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GlareChain_Rebuild(float *block)`
- **Callers:** EventCharaSprite_SetTable256Entry (0x1400D1CA5), PostEffectGlare_Step (0x1400D2409)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds the sixteen levels of the glare blur chain: four-float position records per level, spaced by the glare spread value.

## Behavior

- V: builds sixteen levels of four-float records from the renderer's two size dwords (+4448 and +4452 of the same sub-object) and uses (block +0x0F14 x 0.25) as the per-level offset (read at 0x1400D1EDE, scaled at 0x1400D1EED by a 0.25 constant).
- V: +0x0F14 is the second current glare float, the one the PostEffectGlare column chain_spread feeds.

## Referenced by

- Called by: [PostEffectGlare_Step](PostEffectGlare_Step.md)
- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Name is ours (IDB: sub_1400D1CB8). The records are consumed by the glare blur passes (CharaRenderer_GlareChain).

## Open questions

? what each of the four floats of a chain record is used for in the blur shader.
