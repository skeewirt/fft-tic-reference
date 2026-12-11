# PostEffectLut_Load

- **Address:** `0x1400D24CC`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void PostEffectLut_Load(void *block, uint32_t key, float seconds)`
- **Callers:** MapRenderer_ApplyVariationEffects, EffectRenderer_Init
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads a PostEffectLUT row (table 285) as the target colour of the renderer block's colour lookup.

## Behavior

- V: fetches the row through the cached table pointer qword_143CD9F70 and writes row +8, +0xC and +0x10 into the target colour floats [6], [7] and [8] (0x1400D2565..0x1400D2571).
- V: sub_1400D2414 interpolates the three-component colour from the start values toward the target; the three row floats are the colour's three components (the only proven colour triple among the post-effect rows).

## Referenced by

- Called by: [EffectRenderer_Init](EffectRenderer_Init.md)
- Observed behaviours: [RenderPresentationTablesNeverHoldTheirKey](../behaviors/RenderPresentationTablesNeverHoldTheirKey.md)

## Open questions

None recorded.
