# PostEffectDof_LoadRow

- **Address:** `0x1400D1F54`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void PostEffectDof_LoadRow(void *block, uint32_t key)`
- **Callers:** PostEffectDof_Apply
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads a PostEffectDOF row (table 227, cached in qword_143CD9F78) into the renderer block's depth-of-field values.

## Behavior

- V: writes row +8, +0xC, +0x10 and +0x14 and the byte +0x18, followed by the key, into the block's slots [992..997] (0x1400D1FE6..0x1400D2055): range floats [992..995], an integer [996] and the key [997].

## Referenced by

- Called by: [CharaRenderer_UpdatePostEffects](CharaRenderer_UpdatePostEffects.md), [PostEffectDof_Apply](PostEffectDof_Apply.md)
- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Open questions

None recorded.
