# CharacterAndEffectColumnsNoCodeReads

- **Kind:** observed behaviour
- **Scope:** engine (nxd columns of this round)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [TablesAndTheirReaders](../registries/TablesAndTheirReaders.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The columns of this round for which the code was searched and no reader was found, or whose stores have no reader.

## Behavior

- V: CharShape +0x2E is copied to scene object +966; a scan of displacements 0x3B8..0x3C6 over the code found no reader.
- V: GeneralJob +0x78 seeds the first 21 flags of g_UnitJobFlags at a new game and they are copied to the save work +0x96CC; no reader of these 21 bytes (the readers index from +21).
- V (answered 2026-12-05): RefinedVFXTexture +0x19 (own_texture_wide) is stored per refined texture page 6 / 7 / 8 (g_RefinedVfxPageFlags) and read by HdLayer_BuildTextures as the sheet's row pitch (512 or 256); the reader was missed statically because IDA names its base as an offset of dwThreadAffinityMask.
- V (answered 2026-12-05): RefinedVFXTexture +0x1A (bilinear_filter) is read through renderer +148508 (HdLayer_BuildTextures, HdLayer_MarkEffectRecord); the draw record +20 it sets is the first texture's sampler setting (DrawList_Submit -> DrawList_BindTextures -> DrawList_SetSamplerFilter: bilinear filtering).
- V (answered 2026-12-05): RefinedVFXTexture +0x1C (half_alpha) is read by EffectNxd_HasFlag28; the draw kinds are draw modes and modes 21 / 24 are drawn at half alpha by shader 1017 (record RefinedVfxShaderHalvesAlpha).
- V: Battle (table 83) is fetched by no code at all.

## Open questions

? every reader named as missing above.
