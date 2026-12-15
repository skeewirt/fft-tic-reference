# EngineTextureFiles

- **Kind:** observed behaviour
- **Scope:** engine (0007.pac system/graphics)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [FontDescriptorFile](../formats/FontDescriptorFile.md), [FrequentUtilRenderer_CreateResources](../functions/FrequentUtilRenderer_CreateResources.md), [RadialBlur_Ctor](../functions/RadialBlur_Ctor.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 31 .tex files under system/graphics are three groups: 14 SDF font atlases in font2, 16 64 x 64 blue-noise textures in texture/noise, and one 16 x 16 radial-blur lookup texture.

## Behavior

- V (path list, 0007.pac): the 31 files are the 14 font2/*_font.tex atlases, texture/noise/bn_64_00..15.tex and texture/radial_blur/radial_blur_lut.tex.
- V: each font2 atlas is named by a FontDescriptorFile descriptor's texture_path string and drawn by the SDF text renderer with virtual dimensions twice the atlas size (for example ffto_bunyanpro-regular_font.tex is 1656 x 1656; its .fnt virtual size is 3312 x 3312). The descriptor bunyanpro-regular.fnt names a BunyanPro-Regular atlas that is not in the pack; the shipped one is ffto_bunyanpro-regular.fnt.
- V: the 16 bn_64_NN.tex files are 64 x 64 single-channel textures loaded in one loop by FrequentUtilRenderer_CreateResources from the pointer table at 0x1406C5E60 (the blue noise used by its utility shaders).
- V: radial_blur_lut.tex is 16 x 16 and is loaded by RadialBlur_Ctor, which binds it to the tLUT texture slot next to the t0 source slot of the radial-blur post pass.

## Open questions

? the exact shader math that uses each blue-noise texture and the radial-blur LUT; ? how the LUT's single-channel R8_UNORM value (DXGI format 61 in the converted DDS) maps to blur sample offsets.
