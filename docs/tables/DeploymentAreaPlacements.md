# DeploymentAreaPlacements

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x1407AE2D0`
- **Rows:** 768 rows of 12 bytes
- **Keyed by:** deployment area id (scene variable 53 + index)
- **Read by:** [Deployment_SelectArea](../functions/Deployment_SelectArea.md), [Deployment_LoadAreaPlacement](../functions/Deployment_LoadAreaPlacement.md), [Deployment_PrepareCandidates](../functions/Deployment_PrepareCandidates.md), [GridScreen_Task](../functions/GridScreen_Task.md), [Deployment_FillAreaCellGrid](../functions/Deployment_FillAreaCellGrid.md)
- **Row layout:** [DeploymentAreaPlacementRecord](../structs/DeploymentAreaPlacementRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The placement records of the deployment areas: a 25-bit cell mask, the grid anchor, a facing bit, an orientation byte, the number of party units the area takes, a map id byte and a row number. The code reaches the table only through a pointer stored at 0x1408ECA58 and keeps the current record in a second pointer at 0x1408ECA60. Verdict: designer-data.

## Behavior

- V: the record is the pointer at 0x1408ECA58 plus 12 times the area id; the area id is scene variable 53 + index, and scene variable 52 is the number of areas.
- V: bytes +4 and +5 (the grid anchor), +6 (shifted left 7 into the cells' third byte; 0 in every stock row), +7 (two nibbles: (low + high - 1) & 3 picks one of four cell-building orientations; the same byte modulo 16 picks the fill order of the preview grid) and +8 (the unit count) are read by Deployment_LoadAreaPlacement, Deployment_SelectArea, GridScreen_Task and Deployment_FillAreaCellGrid.
- V: Deployment_PrepareCandidates scans byte +9 for the battle's map id and rewrites that record's +8 to 4.
- V: bytes +10 and +11 are read by no function; in every stock row they hold the row number (0 to 767).

## Notes

Detail and evidence: the sheets Deployment_SelectArea, Deployment_LoadAreaPlacement, Deployment_PrepareCandidates, GridScreen_Task and Deployment_FillAreaCellGrid.

## Open questions

? which nibble of +7 is the facing and which the rotation.
