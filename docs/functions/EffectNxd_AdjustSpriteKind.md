# EffectNxd_AdjustSpriteKind

- **Address:** `0x1400D2D30`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int EffectNxd_AdjustSpriteKind(int kind, int effect)`
- **Callers:** sub_1400D28E4, sub_1400D2964, sub_140310CE4
- **Callees:** EffectNxd_HasFlag28

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Changes an effect sprite's draw kind when the effect row's flag asks for it.

## Behavior

- V: when the effect row's flag byte is set (the row's half_alpha byte, read by EffectNxd_HasFlag28), draw kind 20 becomes 21 and 23 becomes 24.
- V: the draw kind is a draw mode: HdLayer_BuildPrimRecord copies it into the draw record (+76) and DrawList_Submit picks the shader by it. Modes 20 to 25 all use shader 1017 (SHADER_ID_REFINED_VFX); DrawList_Submit sets that shader's m_uiShaderType to 1 for mode 21 and 2 for mode 24, and the shader halves the output alpha for type 1 or 2. Modes 20 and 23 leave the previous record's type.
- V (seen live 2026-12-05, Ifrit = effect 67, traced in DrawList_Submit): with the row's byte set (stock) the cast drew 771 records of mode 24 and none of mode 23; with the byte cleared in memory, none of mode 24 and 752 of mode 23. The byte is set on the 16 summon effects.

## State touched

- Calls: [EffectNxd_HasFlag28](EffectNxd_HasFlag28.md)

## Referenced by

- Observed behaviours: [RefinedVfxShaderHalvesAlpha](../behaviors/RefinedVfxShaderHalvesAlpha.md)

## Notes

Name is ours.

## Open questions

? which effects draw mode 20 (21 when marked); none was traced during a summon.
