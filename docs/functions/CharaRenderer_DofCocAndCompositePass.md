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

- V: selects shader 1029 (SHADER_ID_DEPTH_OF_FIELD_COC) at 0x1400D006F and uploads the current depth-of-field block as constants 0..3 (0x1400D009A, 0x1400D00B4), then overwrites constant 2 with (renderer +0x1038) minus (renderer +0x103C) (0x1400D00C6): the difference of the depth-lookup pair PostEffectDepthLUT columns coc_delta_high and coc_delta_low.
- V: later selects shader 1030 (SHADER_ID_DEPTH_OF_FIELD_COMPOSITE) at 0x1400D0A41 and builds its constants from the current depth-lookup block (0x1400D0A79..0x1400D0B3F): each of the six composite values is doubled and multiplied by twice a renderer scale value (renderer +0x1088, +0x108C, +0x1090).

## State touched

- Calls: [Shader_SetPixelConstants](Shader_SetPixelConstants.md), [RenderCommand_Allocate](RenderCommand_Allocate.md), [RenderCommand_Submit](RenderCommand_Submit.md), [RenderState_PackCommand](RenderState_PackCommand.md)

## Referenced by

- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Name is ours (IDB: sub_1400CFF04). It is a very long function (about 3.6 KB); only the constant uploads of the two passes above were read.

## Open questions

? the roles of the other depth-of-field shader passes it drives (shaders 1028, 1031, 1032 are registered; their use here was not read).
