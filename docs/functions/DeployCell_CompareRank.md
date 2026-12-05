# DeployCell_CompareRank

- **Address:** `0x1401F5208`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int DeployCell_CompareRank(const int *a, const int *b)`
- **Callers:** Deployment_FindFreeCell
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

qsort comparator over deployment cell indices: orders them by the rank byte of the cell.

## Behavior

- V: compares cell byte +5 (the rank copied from EntryArea placement_order) of the two cells in the cell table (qword_140D3AD68 -> the 25 cell records of Deployment_LoadAreaPlacement).

## State touched

- Reads: [g_DeploymentCells](../globals/g_DeploymentCells.md)

## Notes

Record: DeploymentCellRecord.

## Open questions

None recorded.
