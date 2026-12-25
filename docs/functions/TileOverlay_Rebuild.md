# TileOverlay_Rebuild

- **Address:** `0x1400D9054`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void TileOverlay_Rebuild(TileOverlay *obj)`
- **Callers:** not recorded
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByIndex, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Rebuilds the tile mark records of the battle map and the set of battle states that hide the marks.

## Behavior

- V: per-tile 12-byte records from +24 are rebuilt (the redraw byte +6188 is set to 1); then, when the 128-bit state set at +6192 is empty, the code walks the GameModeTypes rows by index and sets (or clears) bit <row key> from the row's byte +0x14 (column hides_tile_marks).
- I: the callers pass the object at g_GameUIManager +0x170 (read in the callers, not in this body).
- V: the squares are looked for in the map's own group only: textured triangles and quads 0 to the counts of the first group record (qword_14114B1E8), corners from MapLayer_GetModel(0), parts from group 0's part table (mesh set +5,766,152); a square in another group gives its tile no height.
- V: a tile's entry (12 bytes from +24) keeps at +4 the lowest corner of its squares (start 0x7FFF) and at +8 the height of the middle of the square whose middle is nearest the tile's middle (28 x, 28 y plus 14 units; start FLT_MAX).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_GameModeTypesTable](../globals/g_GameModeTypesTable.md)

## Referenced by

- Called by: [SceneEnd_Apply](SceneEnd_Apply.md)
- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md), [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md), [MapSquaresAreLookedForInTheMapsOwnGroup](../behaviors/MapSquaresAreLookedForInTheMapsOwnGroup.md), [TileListsOnTheStack](../behaviors/TileListsOnTheStack.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
