# Deployment_LoadAreaPlacement

- **Address:** `0x140303408`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *Deployment_LoadAreaPlacement(int index)`
- **Callers:** Battle_JoinUnitAndLoad, Deployment_AreaOfPlacedUnit, Deployment_CountUnitsInArea, Deployment_Start, sub_1401EF0D8, sub_1401F3060, sub_1401F49EC, sub_1401F5808
- **Callees:** SceneVar_Read, NxdRegistry_Find, NxdTable_GetRowById, NxdTable_GetEntryCount, NxdTable_GetEntryByKeys2, NxdEntry_GetRow, sub_1402FF440

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the deployment area index (scene variable 53 + index): selects its placement record and builds the grid of placeable cells around it.

## Behavior

- V: returns null when the index is not below the number of areas (scene variable 52).
- V: stores the area id in dword_1437A0324 and the placement record (12 bytes at off_1408ECA58 + 12 * area) in off_1408ECA60.
- V: reads the EntryArea table (nxd 244) rows keyed (area, n) for n below 25 and collects byte +4 of each existing row into a 16-byte list in row order.
- V: the placement record's bytes +4 .. +7 pick the orientation and the anchor of a 5 x 5 cell grid (25 eight-byte cell records at 0x1437A01F0): each cell takes its flag byte from the grid at 0x1437A0420, its position offsets from the record +4 / +5 and its facing bits from +6; a cell with a non-zero flag takes the next byte of the collected list.
- V: the flag grid at 0x1437A0420 comes from the placement record's 25-bit cell mask (+0) through sub_1402FF440, which runs in this function, so every call rebuilds the cells from the record.
- I: the list bytes are what each placeable cell shows or assigns; the byte's meaning is not decoded.
- V: cell record +5 = the rank from EntryArea row (area, n) byte +4 (placement_order) for the n-th placeable cell (n < 25); +4 = the cell index among the placeable cells (record DeploymentCellRecord).
- V: record byte +7 holds two nibbles: (low nibble + high nibble - 1) & 3 is stored in dword_1437A0188 at 0x14030363B and selects one of four cell-building orientations (the switch at 0x140303641); record +6 is shifted left 7 and ORed into the third byte of every cell record (bit 7 of its +3), and is 0 in all 768 stock rows.
- V: record bytes +4 and +5 give the cell grid's anchor (cell byte 1 = +4 minus a cell offset plus 2, read at 0x14030366D; cell byte 2 = +5 plus a cell offset minus 2, read at 0x14030367E).
- V: with (ax, ay) = record bytes +4 / +5 and row, col of the filled grid from 0, the orientation (low + high - 1) & 3 gives the cell's tile: 0: x = ax - col + 2, y = ay + row - 2; 1: x = ax - row + 2, y = ay - col + 2; 2: x = ax + col - 2, y = ay - row + 2; 3: x = ax + row - 2, y = ay + col - 2.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Writes: [g_DeploymentCells](../globals/g_DeploymentCells.md)

## Referenced by

- Called by: [Deployment_AdvanceToNextPlace](Deployment_AdvanceToNextPlace.md), [Deployment_AreaOfPlacedUnit](Deployment_AreaOfPlacedUnit.md), [Deployment_AreaUnderCursor](Deployment_AreaUnderCursor.md), [Deployment_CountUnitsInArea](Deployment_CountUnitsInArea.md), [Deployment_MoveCursorToFreeCell](Deployment_MoveCursorToFreeCell.md), [Deployment_ShowGuide](Deployment_ShowGuide.md), [Deployment_Start](Deployment_Start.md)
- Observed behaviours: [DeploymentAcceptsOneToFivePlacedUnits](../behaviors/DeploymentAcceptsOneToFivePlacedUnits.md), [DeploymentCellsAreNotCheckedAgainstTheMapAndCountByTile](../behaviors/DeploymentCellsAreNotCheckedAgainstTheMapAndCountByTile.md)
- Reads tables: [DeploymentAreaPlacements](../tables/DeploymentAreaPlacements.md)

## Open questions

? EntryArea row byte +4 and the placement record bytes +4..+7 are not fully decoded (record: DeploymentAreaPlacementRecord).
