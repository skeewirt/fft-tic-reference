# DrawList_Submit

- **Address:** `0x1403CDA40`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void DrawList_Submit(Renderer *renderer, DrawList *list)`
- **Callers:** sub_1401E8364, sub_14025650C, sub_1402569F8, sub_140256C20, sub_1402F3284
- **Callees:** DrawList_BindTextures, DrawList_SetSamplerFilter, Shader_SetPixelConstants, EffectNxd_DepthBiasFloat, RenderCommand_Allocate, RenderState_PackCommand, RenderCommand_Submit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns a run of 152-byte draw records into GPU draw commands, starting a new batch whenever the shader state a record needs differs from the last one.

## Behavior

- V: per record it reads byte +0 (primitive type), byte +1 (flags: bit 0x40 = untextured), dwords +4..+16 (four texture handles), +20..+32 (one sampler setting per texture), +76 (draw mode), +84, +96 and byte +148 (a DepthBias id, applied through EffectNxd_DepthBiasFloat).
- V: a record with flag 0x40 binds shader 1000; otherwise the shader is the draw mode's entry in the mode table (renderer +24 + 12 x mode, filled by DrawMode_BuildShaderTable), with 1002 turned into 1023 in one case.
- V: on that path it also sets the pixel shader's m_uiShaderType (constant buffer offset 0x18, passed to Shader_SetPixelConstants): 1 for draw modes 12, 13 and 21; 2 for modes 14 and 24; 0 for modes 11, 15 and 16. Modes 20, 22, 23 and 25 do not set it: they keep the value the previous record of the same call left (0 at the start of the call).
- V: the textures and their sampler settings are bound by DrawList_BindTextures (record +4 with +20, +8 with +24, +12 with +28, +16 with +32).
- V: with a variant (two render globals set: dword_142E7FC98 non-zero and unk_142E7FAFC == 1, both 1 when read live 2026-12-05) the batch takes the variant's depth bias: renderer +147716 + 24 x variant (kept by HdLayer_FrameUpdate), or, when the record's byte +148 names a DepthBias row, that row's value x renderer +148052; a value above 1.2e-7 in size goes to RenderState_SetDepthBias (with the entry's +8 and +12), and the state is cleared after the batch.
- V: reads the mesh-set dword at +6070656 at 0x1403CE386 (the value MapRenderer_ApplyMapRow stored there from the Map variation byte +0x45, column use_scene_light_color; the element offset itself is not in this body); non-zero sets three colour floats from dword_142E8006C / 70 / 74 scaled by 1/128 (written by sub_14027AB34 from the scene light record), zero leaves the values as they were.
- V (2026-12-26): the list keeps room for 6 vertices a record, the buffer for the graphics card for 4 (320 bytes a record, 0x1403CD9B7); a record adds 6 at most, and the copy is made without a test.

## State touched

- Calls: [DrawList_BindTextures](DrawList_BindTextures.md), [DrawList_SetSamplerFilter](DrawList_SetSamplerFilter.md), [Shader_SetPixelConstants](Shader_SetPixelConstants.md), [EffectNxd_DepthBiasFloat](EffectNxd_DepthBiasFloat.md), [RenderCommand_Allocate](RenderCommand_Allocate.md), [RenderState_PackCommand](RenderState_PackCommand.md), [RenderCommand_Submit](RenderCommand_Submit.md)

## Referenced by

- Observed behaviours: [AWrittenBufferIsCopiedWholeEveryFrame](../behaviors/AWrittenBufferIsCopiedWholeEveryFrame.md), [BattleDrawingBuffersHoldFixedCounts](../behaviors/BattleDrawingBuffersHoldFixedCounts.md), [MapLightFormula](../behaviors/MapLightFormula.md), [RefinedVfxShaderHalvesAlpha](../behaviors/RefinedVfxShaderHalvesAlpha.md), [WhatIsDrawnInFrontInABattle](../behaviors/WhatIsDrawnInFrontInABattle.md)

## Notes

Name is ours (was sub_1403CDA40).

## Open questions

None recorded.
