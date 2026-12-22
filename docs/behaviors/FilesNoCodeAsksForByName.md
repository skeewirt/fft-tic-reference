# FilesNoCodeAsksForByName

- **Kind:** observed behaviour
- **Scope:** engine (files of char, system/graphics and nxd)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [CharaRenderer_Init](../functions/CharaRenderer_Init.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Of the loose engine files, some have no reader: no string of the executable names them and no table lists them.

## Behavior

- V: CharaRenderer_Init loads char/chara_shadow.tga (the shadow under a menu figure), char/shape_blank.tga and char/chara_ripples.tga. char/shape_error.tga is named nowhere.
- V: the two models (bake_light_sphere.mdl, decalcube.mdl) and three materials (bake_light_sphere.mtl, default_basic.mtl, default_decal.mtl) of system/graphics are named nowhere in the executable.
- V: of the three table lists in nxd/, only nxd/root.nxl (246 tables) is opened (GameTelemetryManager_Construct; read by NxdRegistry_LoadRootNxl). nxd/root.nxl_ffto (17 tables) and nxd/root.nxl_faith (540 tables, 26 of them with a file in the game) are named nowhere.
- V: system/savedata/ICON0.PNG is the picture the game writes beside a save (sub_14002BA44).

## Open questions

? whether the models and materials are reached by a number or a hash instead of a name.
