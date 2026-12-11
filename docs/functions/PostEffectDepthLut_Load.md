# PostEffectDepthLut_Load

- **Address:** `0x1400CE9FC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void PostEffectDepthLut_Load(void *block, uint32_t key)`
- **Callers:** MapRenderer_ApplyVariationEffects, EffectRenderer_Init
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads a PostEffectDepthLUT row (table 284) into the target half of the renderer block's depth lookup values.

## Behavior

- V: fetches the row through the cached table pointer qword_143CD9F58 and writes the row's +8 and +0xC into target slots [22] and [23] and +0x10..+0x24 into target slots [16..21] (0x1400CEA88..0x1400CEB2D).
- V: sub_1400CE8B4 interpolates the start slots [8..15] toward the target slots [16..23] into the current slots [0..7] (block layout: PostEffectBlock).
- ?: what each of the eight floats does inside the depth shader (only their loads and the interpolation were read).

## Referenced by

- Called by: [EffectRenderer_Init](EffectRenderer_Init.md)
- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Open questions

None recorded.
