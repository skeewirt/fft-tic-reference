# EffectRenderer_Init

- **Address:** `0x1400CEB4C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void EffectRenderer_Init(void *block)`
- **Callers:** not recorded
- **Callees:** PostEffectDepthLut_Load, EventCharaSprite_SetTable256Entry, PostEffectLut_Load, PostEffectDof_Apply, TextureObj_Commit

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Initialises the post-effect renderer block (g_CharaRenderer + 148512): loads the PostEffect row 0 picture, then the first row of the four lookup tables and binds the sampler names.

## Behavior

- V: fetches PostEffect (table 228, cached in qword_143CD9F68) row key 0 and reads only the string offset at row +8 (0x1400CEEA2, 0x1400CEEC0, 0x1400CEEDA): the resolved string goes to sub_1403D090C and then TextureObj_Commit. Nothing reads +0, +4 or +0xC of the row.
- V: loads row 0 of PostEffectDepthLUT (284, via PostEffectDepthLut_Load, 0x1400CEF8B), PostEffectGlare (256, EventCharaSprite_SetTable256Entry, 0x1400CEF81), PostEffectLUT (285, PostEffectLut_Load, 0x1400CEFB4) and PostEffectDOF (227, through PostEffectDof_Apply, which fetches the row in its own body at 0x1400D1AC1).
- V: then commits the first texture and binds the sampler names 'tVertex', 'tTexture0'..'tTexture3' and 'sSampler0'..'sSampler3'.

## State touched

- Calls: [PostEffectDepthLut_Load](PostEffectDepthLut_Load.md), [EventCharaSprite_SetTable256Entry](EventCharaSprite_SetTable256Entry.md), [PostEffectLut_Load](PostEffectLut_Load.md), [PostEffectDof_Apply](PostEffectDof_Apply.md), [TextureObj_Commit](TextureObj_Commit.md)

## Referenced by

- Observed behaviours: [NamedTgaTextures](../behaviors/NamedTgaTextures.md)

## Open questions

None recorded.
