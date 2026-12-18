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

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByIndex](NxdTable_GetEntryByIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_GameModeTypesTable](../globals/g_GameModeTypesTable.md)

## Referenced by

- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [GameModeTypesRowsAreKeyedByBattleState](../behaviors/GameModeTypesRowsAreKeyedByBattleState.md), [MapHighlightsAreFacesOfTheModel](../behaviors/MapHighlightsAreFacesOfTheModel.md), [TileListsOnTheStack](../behaviors/TileListsOnTheStack.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md), [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
