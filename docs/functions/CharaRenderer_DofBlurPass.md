# CharaRenderer_DofBlurPass

- **Address:** `0x1400CF9BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CharaRenderer_DofBlurPass(void *renderer, ...)`
- **Callers:** sub_1400CF914 (0x1400CF964)
- **Callees:** Shader_SetPixelConstants, RenderCommand_Allocate, RenderCommand_Submit, RenderState_PackCommand, sub_1403CB40C, sub_1403CB4E0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Draw pass of the depth-of-field effect that blurs with the Gaussian blur shader and the depth-of-field shader: uploads the current depth-of-field block as pixel constants.

## Behavior

- V: selects shader 1027 (SHADER_ID_DEPTH_OF_FIELD) at 0x1400CFCDE, copies the current depth-of-field floats (block +0x0F50..) into the constant block (0x1400CFCFA), stores it (0x1400CFD19) and uploads it (0x1400CFD20); the fifth constant is renderer +0x1004.
- V: reads the integer at block +0x0F60 (the blur span) at 0x1400CFA04, stores its float value as constant 3 at 0x1400CFA2C and uploads it for shader 1026 (SHADER_ID_SPRITE_GAUSSIAN_BLUR, selected at 0x1400CFC85) at 0x1400CFA5E.

## State touched

- Calls: [Shader_SetPixelConstants](Shader_SetPixelConstants.md), [RenderCommand_Allocate](RenderCommand_Allocate.md), [RenderCommand_Submit](RenderCommand_Submit.md), [RenderState_PackCommand](RenderState_PackCommand.md)

## Referenced by

- Observed behaviours: [PostEffectRowValuesReachTheShadersAsPixelConstants](../behaviors/PostEffectRowValuesReachTheShadersAsPixelConstants.md)

## Notes

Name is ours (IDB: sub_1400CF9BC). The four depth-of-field floats are the PostEffectDOF row values after PostEffectDof_Apply turned the two range columns into world distances around the focus distance; the integer is the row column blur_span.

## Open questions

? what constants 2 and 3 of the depth-of-field shader do inside the shader (only their positions are established).
