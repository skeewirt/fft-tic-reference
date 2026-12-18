# BattleMap_LoadTiles

- **Address:** `0x140248E08`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long BattleMap_LoadTiles(unsigned char *grid)`
- **Callers:** MapBlock_RunCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies a map's tile grid from its resource file into g_BattleTileTable.

## Behavior

- V: grid byte 0 is the width and byte 1 the depth (g_BattleMapSize); 512 tile records of 8 bytes follow, 256 per level.
- V: the bits are copied field by field: byte 0 bits 0..5 and 6, bytes 1 and 2, byte 3 bits 0..4 and 5..7, byte 4, byte 5 bits 0..4, 5 and 6 and 7, byte 6 bits 0, 1, 2..3, 4..6 and 7, byte 7 both halves.
- V: together they leave every bit of the record as the file has it but bit 7 of byte 0, which keeps the table's own value (byte 0 takes bits 0..6 only; each later partial copy is followed by one that covers the rest of the byte).
- V: two maps are corrected here: map 52 closes 16 tiles to the cursor (byte 6 bit 0) and map 62 sets byte 2 (the height) of three tiles to 7.

## State touched

- Writes: [g_BattleTileTable](../globals/g_BattleTileTable.md)

## Referenced by

- Called by: [MapBlock_RunCommand](MapBlock_RunCommand.md)
- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [MapCasesByNumberWithoutEffectInHd](../behaviors/MapCasesByNumberWithoutEffectInHd.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md)
- Reads file formats: [MapResourceFile](../formats/MapResourceFile.md)

## Open questions

None recorded.
