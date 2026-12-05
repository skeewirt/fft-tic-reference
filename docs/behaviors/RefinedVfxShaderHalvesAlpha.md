# RefinedVfxShaderHalvesAlpha

- **Kind:** observed behaviour
- **Scope:** engine (battle effects, shader 1017)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [DrawList_Submit](../functions/DrawList_Submit.md), [Shader_SetPixelConstants](../functions/Shader_SetPixelConstants.md), [DrawMode_BuildShaderTable](../functions/DrawMode_BuildShaderTable.md), [EffectNxd_AdjustSpriteKind](../functions/EffectNxd_AdjustSpriteKind.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The refined effect shader (SHADER_ID_REFINED_VFX, id 1017, used for draw modes 20 to 25) halves the alpha it outputs when its constant m_uiShaderType is 1 or 2; the draw list sets 1 for draw mode 21 and 2 for draw mode 24.

## Behavior

- V: the shader is registered by sub_1403CD018 with its vertex program at 0x1406E18C0 (2048 bytes) and its pixel program at 0x1406E2CA0 (5816 bytes); both are compiled HLSL (DXBC, ps_5_0) whose reflection data names the constants.
- V: the pixel program's constant buffer cbDrawPS is 176 bytes; the program uses only m_uiShaderType (+24), m_vDebugParam (+96: x = 1 draws flat white at alpha 0.5; x = 2 or 3 replace the colour), m_isSTP (+112) and m_isARB (+116); the other members are present but unused.
- V: the program samples two textures, multiplies by the vertex colour, discards a pixel whose alpha is 0, and, when m_uiShaderType is 1 or 2 (or m_vDebugParam.x is 4), writes half the alpha.
- V: DrawList_Submit writes m_uiShaderType: 1 for draw modes 12, 13, 21; 2 for 14, 24; 0 for 11, 15, 16; other modes keep the previous record's value within one call.
- V (seen live 2026-12-05, Siedge Weald random battle, Ifrit = effect 67): with the effect row's half_alpha byte set (stock) the cast drew 771 textured records of mode 24 through the shader-1017 branch and none of mode 23; with the byte cleared in memory the same cast drew none of mode 24 and 752 of mode 23. No record of either mode was traced while the menus were open.

## Open questions

? the half-transparent look was proven from the shader code and the traced draw mode, not compared on screen.
