# NamedTgaTextures

- **Kind:** observed behaviour
- **Scope:** engine (TGA files under char/, ui/ and vfx/post_process/)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [CharaRenderer_Init](../functions/CharaRenderer_Init.md), [EffectRenderer_Init](../functions/EffectRenderer_Init.md), [NxdDataPostEffect](../tables/NxdDataPostEffect.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The loose TGA pictures named by code: seven character/UI textures loaded by CharaRenderer_Init, and the two post-process screen filters named by PostEffect table rows 0 and 1.

## Behavior

- V: CharaRenderer_Init loads char/shape_blank.tga, char/chara_shadow.tga, char/chara_ripples.tga, ui/ui_blank.tga, ui/direction.tga, ui/direction_select.tga and ui/sword.tga by name (the sheet lists them); each is a plain TGA picture.
- V: char/shape_error.tga and ui/ui_error.tga have no string reference in the executable (byte scan of both names); their use is not recorded by any code path found.
- V (data, NxdDataPostEffect table 228): row 0 has vfx/post_process/ffto_screen_filter_0.tga and row 1 has vfx/post_process/ffto_screen_filter_1.tga in its VFXFilePath column (+8). EffectRenderer_Init fetches row 0 and loads that picture through TextureObj_Commit; only row 0 is fetched by the code that reads the table cache qword_143CD9F68.
- V: the bg/ui/panel/*.tga files are a separate group (battle range, target and cursor overlays) not covered by these name references.

## Open questions

? whether char/shape_error.tga and ui/ui_error.tga are leftovers or are loaded through a path not held as a string; ? whether any map or state selects PostEffect table row 1.
