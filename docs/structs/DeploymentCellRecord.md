# DeploymentCellRecord

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 8 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One of the 25 eight-byte cell records of the loaded deployment area (g_DeploymentCells), rebuilt by Deployment_LoadAreaPlacement from the area's placement record and the EntryArea rows.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="placeable"></a>`0x0` | placeable | `uint8` | V | 1 when the cell is a deployment cell. |
| <a id="tile_x"></a>`0x1` | tile_x | `uint8` | V | Tile x of the cell. |
| <a id="tile_y"></a>`0x2` | tile_y | `uint8` | V | Tile y of the cell. |
| <a id="layer_and_facing"></a>`0x3` | layer_and_facing | `uint8` | V | Bit 7 = the height layer; the low bits hold the facing / area code (0..3); bits 0x60 are kept. |
| <a id="cell_index"></a>`0x4` | cell_index | `uint8` | V | The cell's index among the placeable cells. |
| <a id="rank"></a>`0x5` | rank | `uint8` | V | The rank from EntryArea placement_order for the n-th placeable cell (n < 25); 0 = none. Deployment_FindFreeCell and DeployCell_CompareRank order the cells by it. |

## Behavior

- V: Deployment_LoadAreaPlacement writes +5 from the EntryArea row (area, n) byte +4 for the n-th placeable cell.
- V: Deployment_FindFreeCell reads +5 when any placeable cell has a rank; DeployCell_CompareRank compares it.

## Referenced by

- Global instances: [g_DeploymentCells](../globals/g_DeploymentCells.md)

## Notes

Bytes +6 and +7 were not described in the notes. Placement record: DeploymentAreaPlacementRecord.

## Open questions

? bytes +6 and +7.
