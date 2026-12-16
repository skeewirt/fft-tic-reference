# MapRenderer_ApplyMapRow

- **Address:** `0x1400D5374`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapRenderer_ApplyMapRow(void *renderer, unsigned mapId, int variation, int kind)`
- **Callers:** MapBlock_ApplyLayerCommand
- **Callees:** MapTextures_Reset, MapMesh_Reset, NxdTable_GetRowById, MapRenderer_ApplyVariationEffects, EffectNxd_DepthBiasFloat

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tears down a mesh set that belongs to another map or variation, then applies the chosen variation of the map's Map row to the renderer's post-effect settings.

## Behavior

- V: when the mesh set holds an id and it differs from the requested one, or the kind code is non-zero, or the texture set was built for another variation: the mesh and texture sets are reset (MapTextures_Reset, MapMesh_Reset) and the loaded-id field set to -1.
- V: the Map row of the id is read with the generic row lookup; a missing row ends the function with nothing applied.
- V: the variation element at index `variation` (row + variations offset + 72 * index) feeds MapRenderer_ApplyVariationEffects with its post-effect keys at +0x14 (glare), +0x18 (LUT), +0x1C (depth LUT) and +0x28 (depth of field); those four offsets are read in the callee as dword indices 5, 6, 7 and 10, so they do not appear in this body.
- V: the element's byte +0x45 is stored as a dword into the mesh set at +6070656; byte +0x46 into the renderer sub-object at +1097 (lut_row_offset); +0x47 == 0 into the renderer byte +147905 (with +147904 set to 1).
- V: element +0x2C non-zero: EffectNxd_DepthBiasFloat (DepthBias row, key = the member) replaces the renderer's depth bias at +147840.
- V: element float +0x20 is stored in dword_1407DC6DC; the effect scale limits are max(1.0, dword_1407DC6E0, +0x20, dword_1407DC6E4) times dword_142E7FAF8, stored times 4096 in dword_1407DC4F8 and times 2048 in dword_1407DC6C8 (the same formula as EffectNxd_LoadRow).
- V: the variation element's byte +0x45 is read at 0x1400D54B1, +0x46 at 0x1400D54C9 and +0x47 at 0x1400D54F0; the float +0x20 at 0x1400D5560 and the dword +0x2C at 0x1400D5539; the byte +0x44 is touched by no code anywhere, and the keys at +0x18, +0x1C and +0x28 are read in MapRenderer_ApplyVariationEffects, not here.
- V: the stored +0x45 value is read back by DrawList_Submit (the load is in that function): non-zero selects the scene light colour for the block's draw (column use_scene_light_color).
- V: the variation byte +0x47 sets the depth write of draw layer 7 of the renderer's layer state table (structure CharaRendererLayerStates at g_CharaRenderer + 0x24104): the word at +0x241C0 (layer 7 depth test and depth write) is set to 0x0101 (0x1400D54D2), the layer 7 compare function +0x241BC is written (0x1400D54EA), then +0x241C1 = (byte +0x47 == 0) (0x1400D5500), so a non-zero +0x47 turns depth writing off for that layer (column no_depth_write). Layer 5 is set to depth test and write on (+0x24190 = 0x0101, 0x1400D54F4).
- V: seen live: DrawList_Submit reads the layer 7 record every frame of a battle (0x1403CE4A1, 0x1403CE4A9, 0x1403CE4B1) and passes it to Gpu_SetDepthState.

## State touched

- Calls: [MapTextures_Reset](MapTextures_Reset.md), [MapMesh_Reset](MapMesh_Reset.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [MapRenderer_ApplyVariationEffects](MapRenderer_ApplyVariationEffects.md), [EffectNxd_DepthBiasFloat](EffectNxd_DepthBiasFloat.md)

## Referenced by

- Appears in flows: [MapRendererBuildPath](../flows/MapRendererBuildPath.md)
- Called by: [MapBlock_ApplyLayerCommand](MapBlock_ApplyLayerCommand.md)
- Observed behaviours: [MapLightFormula](../behaviors/MapLightFormula.md), [MapTablesBytesAndTablesNothingReads](../behaviors/MapTablesBytesAndTablesNothingReads.md), [MapVariationChosenBySceneVariables](../behaviors/MapVariationChosenBySceneVariables.md), [TableValuesStoredButNeverRead](../behaviors/TableValuesStoredButNeverRead.md)

## Open questions

?: what the two derived scale globals and the +0x45 / +0x47 flags drive in the drawn picture.
