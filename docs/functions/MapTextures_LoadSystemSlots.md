# MapTextures_LoadSystemSlots

- **Address:** `0x1400CA47C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int MapTextures_LoadSystemSlots(void *textureSet)`
- **Callers:** MapBlock_ApplyLayerCommand
- **Callees:** sub_1403CAC84

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Requests the 8 system textures of the map: names from RefinedBgSystemTexture, default colour table when there is none.

## Behavior

- V: for slot 0..7 reads leaf n of the child (map id, 0) of table 141; the name comes from the array chosen by the kind code or the variation; the path is the map id in three digits as a folder plus the name and .tga.
- V: no row, an empty array or an empty first character uses the stock default colour table file; there is no bound on the map id here.
- V: for the 8 slots it fetches table 141 rows of (map id, 0) by index; when manager[12733] != 0 and manager[12734] >= 0 the index is manager[12734] and the name list is the row's second list (+0x10, count +0x14), otherwise the index is manager[12732] and the list is the first one (+8, count +0xC); an element is a relative string offset; the path is 'bg/textures/%03d/%s.tga' with manager[12730] (the map id); an empty or absent name uses the default colour table texture.
- V: the manager values come from MapBlock_ApplyLayerCommand (0x1402523B0): manager[12733] = the layer value, manager[12734] = that value minus 1 when above 0, manager[12732] = the map value when the layer value is <= 0, manager[12730] = the map id.

## Referenced by

- Appears in flows: [MapRendererBuildPath](../flows/MapRendererBuildPath.md)
- Called by: [MapBlock_ApplyLayerCommand](MapBlock_ApplyLayerCommand.md)
- Observed behaviours: [MapRendererTableRowFallbacks](../behaviors/MapRendererTableRowFallbacks.md), [MapTextureRowsAreReadOnlyForMapIdsUpToOneTwentySeven](../behaviors/MapTextureRowsAreReadOnlyForMapIdsUpToOneTwentySeven.md), [RandomBattleModeSelectsTheLightingVariantOfAMapsTextures](../behaviors/RandomBattleModeSelectsTheLightingVariantOfAMapsTextures.md), [UnitLightPictures](../behaviors/UnitLightPictures.md)

## Open questions

?: the texture manager's answer to a missing file.
