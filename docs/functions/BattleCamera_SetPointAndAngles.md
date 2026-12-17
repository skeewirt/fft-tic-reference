# BattleCamera_SetPointAndAngles

- **Address:** `0x140303F18`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long BattleCamera_SetPointAndAngles(const short point[3], const short angles[3])`
- **Callers:** MapBlock_RunCommand
- **Callees:** BattleMap_GetTileRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the point the battle camera looks at and its three angles at once, and puts the tile cursor on the tile there.

## Behavior

- V: the point is given with its signs turned (x, height and y each times -4096 into renderer +147596..+147604 and +147700..+147708); each angle is cut to 13 bits.
- V: the cursor's tile is the point divided by 114,688, level 0; the height looked at becomes that tile's own height.
- V: MapBlock_RunCommand calls it for the commands 131 (the point) and 132 (the angles) of a map block, with the other of the two as the renderer keeps it (+147540 the point, +147524 the angles as numbers). V (data): no stock block has either command.
- V (seen live 2026-12-17): with a command 132 of 342, 0x200, 0 in a block, a random battle's deployment still began at 0xE00: the angle is not left as the command sets it.

## State touched

- Calls: [BattleMap_GetTileRecord](BattleMap_GetTileRecord.md)

## Referenced by

- Observed behaviours: [BattleCameraGoesThroughTheEventsView](../behaviors/BattleCameraGoesThroughTheEventsView.md)

## Open questions

None recorded.
