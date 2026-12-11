# PostEffectDof_Apply

- **Address:** `0x1400D1AB8`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void PostEffectDof_Apply(void *block, uint32_t key)`
- **Callers:** MapRenderer_ApplyVariationEffects, EffectRenderer_Init
- **Callees:** PostEffectDof_LoadRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a PostEffectDOF row (table 227): turns its range values into the near and far depth-of-field distances around the map's focus distance.

## Behavior

- V: loads the row through PostEffectDof_LoadRow, then builds near = focus + range[992] and far = focus - range[993] from the block's focus distance (+4080) and interpolates the four-float block and the integer into +3920..+3936 (sub_1400D2124).
- ?: what the other row floats and the integer mean in the shader.

## State touched

- Calls: [PostEffectDof_LoadRow](PostEffectDof_LoadRow.md)

## Referenced by

- Called by: [EffectRenderer_Init](EffectRenderer_Init.md)
- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Open questions

None recorded.
