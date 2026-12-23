# CharaRenderer_DofCocAndCompositePass

- **Address:** `0x1400CFF04`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CharaRenderer_DofCocAndCompositePass(void *renderer, ...)`
- **Callers:** sub_1400CF914 (0x1400CF95A)
- **Callees:** Shader_SetPixelConstants, RenderCommand_Allocate, RenderCommand_Submit, RenderState_PackCommand, sub_1403CB40C, sub_1403CB4E0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draw pass that builds the circle of confusion and composites the depth-of-field result: uploads the current depth-of-field block and the depth-lookup block as pixel constants.

## Behavior

- V: selects shader 1029 (SHADER_ID_DEPTH_OF_FIELD_COC) at 0x1400D006F and uploads the current depth-of-field block as constants 0..3 (0x1400D009A, 0x1400D00B4), then writes renderer +0x1038 (PostEffectDepthLUT tint_depth_high) and its difference with renderer +0x103C (tint_depth_low) as two further constants of the same block (0x1400D00C1, 0x1400D00CE), which the shader reads as constants 20 and 21: z = saturate((tint_depth_high - depth) / difference) below tint_depth_high, else 0.
- V: later selects shader 1030 (SHADER_ID_DEPTH_OF_FIELD_COMPOSITE) at 0x1400D0A41 and builds its constants from the current depth-lookup block (0x1400D0A79..0x1400D0B3F): the six composite values are the two tints, high_tint_r/g/b (constants 1-3) and low_tint_r/g/b (constants 20-22), each doubled and multiplied by a renderer channel scale (renderer +0x1088, +0x108C, +0x1090); the shader outputs colour x lerp(high tint, low tint, z).

## State touched

- Calls: [Shader_SetPixelConstants](Shader_SetPixelConstants.md), [RenderCommand_Allocate](RenderCommand_Allocate.md), [RenderCommand_Submit](RenderCommand_Submit.md), [RenderState_PackCommand](RenderState_PackCommand.md)

## Referenced by

- Observed behaviours: [AHeldWeaponIsSoftenedByTheFocusBlurFromSomeViews](../behaviors/AHeldWeaponIsSoftenedByTheFocusBlurFromSomeViews.md), [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Name is ours (IDB: sub_1400CFF04). It is a very long function (about 3.6 KB); only the constant uploads of the two passes above were read.

## Open questions

? the roles of the other depth-of-field shader passes it drives (shaders 1028, 1031, 1032 are registered; their use here was not read).
