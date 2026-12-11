# Shader_SetPixelConstants

- **Address:** `0x1403D0694`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void Shader_SetPixelConstants(Shader *shader, const void *constants)`
- **Callers:** DrawList_Submit, CharaRender_SubmitQuads, CharaRenderer_GlareChain, sub_1400CF9BC, sub_1400CFF04, sub_1400D0D3C, sub_1403CC7C0
- **Callees:** sub_14003E120, sub_14003E228

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies a 176-byte block into the bound shader's pixel constant buffer, when it differs from the last one.

## Behavior

- V: with no block it uses zeros, with the dwords at +160 and +164 set to 255 (copied from a constant in the data section).
- V: it compares the block with the copy at shader +160 (176 bytes) and, when the copy is not valid (bit 4 of shader +336) or differs, stores it and writes it into the constant buffer of shader +72.
- V: for the built-in shaders the block is the pixel shader's cbDrawPS (names from the shader's own reflection data): m_DrawParamPS +0, m_uiMode +16, m_uiDepth +20, m_uiShaderType +24, m_lutBlendFactor +28 ... m_ClutCommand_uiType1 +164.

## Referenced by

- Called by: [CharaRenderer_DofBlurPass](CharaRenderer_DofBlurPass.md), [CharaRenderer_DofCocAndCompositePass](CharaRenderer_DofCocAndCompositePass.md), [DrawList_Submit](DrawList_Submit.md)
- Observed behaviours: [RefinedVfxShaderHalvesAlpha](../behaviors/RefinedVfxShaderHalvesAlpha.md)

## Notes

Name is ours (was sub_1403D0694).

## Open questions

None recorded.
