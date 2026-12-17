# MapBlock_ApplyLayerCommand

- **Address:** `0x1402523B0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void MapBlock_ApplyLayerCommand(void *block, void *tables, int layer)`
- **Callers:** MapBlock_RunCommand
- **Callees:** MapRow_SelectVariation, MapRenderer_ApplyMapRow, MapMesh_Load, MapRenderer_ReuseLoadedMesh, MapTextures_Reset, MapTextures_LoadSystemSlots, MapTextures_LoadMapSlots, MapAnim_Load

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies one layer's records of the loaded map block to the draw tables and, for layer 0 in the enhanced graphics mode, starts the map mesh, texture and anim loads.

## Behavior

- V: reads the map block's u16 token stream and fills one 0xA8-byte layer record; writes 0x79 to the word after the battle tile table.
- V: copies the layer's tile and polygon records from the block into the global draw tables; this part does not read any renderer data table.
- V: reads scene variables 39 (the story event number), 48 (map state), 36 (night) and 35 (weather level) and calls MapRow_SelectVariation with the map id on every call (any layer); the chosen index and kind code are stored in the global work record at +116 and +120 (MapBlock_RunCommand reads the index from there).
- V: for layer 0 with the graphics-mode flag non-zero: MapRenderer_ApplyMapRow, a second read of the Map row's chosen variation element, then MapMesh_Load (given scene variables 48 and 34, the index and the kind) when the mesh set's loaded-id field is -1, else MapRenderer_ReuseLoadedMesh.
- V: from the chosen element, its floats at +0x30 and +0x34 are stored into the battle control block at +689068 and +689072, and (value * 12 - 36) * 4096 as integers at +689084 and +689088.
- V: +689084 and +689088 are read by BattleView_MoveFree, the limits for moving the view by hand; +689068 and +689072 (the same floats as they are) have no reader found.
- V: a mesh load that returns 0 is followed by MapTextures_Reset, the id fields of the texture set, MapTextures_LoadSystemSlots, MapTextures_LoadMapSlots and MapAnim_Load; any other result skips all of them (the result is tested right after the call).
- V: ids 15 and 33 skip the texture steps as well; id 53 sets one extra node bit; ids 6, 62 and 92 adjust single stock tile records.
- V: the constructor of the battle control block (sub_1401E9B1C) sets +689064 = 1, +689072 = 0, +689076 = 2.0 and +689084 = 0. The block's address +689064 goes to BattleView_MoveFree and BattleView_MoveOnGround; the first keeps the camera's height between the two numbers at +689084 and +689088, so the Map variation columns view_lowest and view_highest say how low and how high the player can move the view.
- V: corrected 2026-12-16: this sheet said the two columns end in dead stores. A watch over two battle loads and several turns had logged only writes, for nobody moved the view by hand, and the two callees were taken to ignore the address.

## State touched

- Calls: [MapRow_SelectVariation](MapRow_SelectVariation.md), [MapRenderer_ApplyMapRow](MapRenderer_ApplyMapRow.md), [MapMesh_Load](MapMesh_Load.md), [MapRenderer_ReuseLoadedMesh](MapRenderer_ReuseLoadedMesh.md), [MapTextures_Reset](MapTextures_Reset.md), [MapTextures_LoadSystemSlots](MapTextures_LoadSystemSlots.md), [MapTextures_LoadMapSlots](MapTextures_LoadMapSlots.md), [MapAnim_Load](MapAnim_Load.md)
- Writes: [g_SceneTaskSlots](../globals/g_SceneTaskSlots.md)

## Referenced by

- Called by: [MapBlock_RunCommand](MapBlock_RunCommand.md)
- Observed behaviours: [AFailedMeshLoadSkipsEveryLaterRendererStep](../behaviors/AFailedMeshLoadSkipsEveryLaterRendererStep.md), [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md), [MapVariationChosenBySceneVariables](../behaviors/MapVariationChosenBySceneVariables.md), [TableValuesStoredButNeverRead](../behaviors/TableValuesStoredButNeverRead.md)

## Open questions

?: the meaning of the block's record fields beyond the ones copied.
