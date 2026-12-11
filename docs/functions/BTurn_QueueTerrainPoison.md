# BTurn_QueueTerrainPoison

- **Address:** `0x14030C2C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64 BTurn_QueueTerrainPoison(_BYTE *unit)`
- **Callers:** Battle_TurnEngine
- **Callees:** Battle_ResultReset, Status_FilterPendingSets

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Queues Poison for a unit that stands on a harmful terrain tile and passes the filter of the status rules.

## Behavior

- V: returns 0 when the unit row is empty, or the unit is Crystal, KO or Jumping (mask 0x64 of +97), Stone or Chest (mask 0x81 of +98), or its +0x1B4 bit 0x40 is set.
- V: returns 0 when the unit is Float (bit 0x40 of +99); for a unit whose +0x1B4 is negative the Float test is made on the unit named by the low five bits of +0x1B4 instead.
- V: points g_BattleActingUnit and g_BattleActionBlock at the unit and its result block, resets the result block, then reads the terrain flags of the unit tile (tile table at g_BattleTileTable, layer bit 7 of +81, x +79, y +80) through the 64-entry table at 0x14067F750 + 64; returns 0 when its bit 0x80 is clear.
- V: otherwise sets the pending-add byte at block +32 to 0x80 (Poison, id 24), runs Status_FilterPendingSets(0) and returns 0 when the filter leaves nothing; else sets the result flag at block +39 to 8 and returns 1.
- V: this is the only reader of the flag half (bytes 64..127) of the terrain table, and it tests only bit 7 (a signed compare with zero); bits 0..6 of every flag byte are read by nothing (the ten readers of the first half mask the tile byte with 0x3F, so none reaches it). Bit 7 is the harmful-terrain flag.
- V: the flag byte is tested at 0x14030C36A (a compare against zero with a signed jump, so bit 7 decides); in the stock table only the byte for terrain kind 11 (flag half offset 75) has the bit, every other flag byte is 0.

## State touched

- Calls: [Status_FilterPendingSets](Status_FilterPendingSets.md)

## Referenced by

- Observed behaviours: [GeomancyAbilityFollowsTheTerrainUnderTheUnit](../behaviors/GeomancyAbilityFollowsTheTerrainUnderTheUnit.md), [TerrainTableOnlyTheHarmfulBitIsRead](../behaviors/TerrainTableOnlyTheHarmfulBitIsRead.md)
- Reads tables: [TerrainProperties](../tables/TerrainProperties.md)

## Notes

Name is ours. The terrain flag table at 0x14067F750 is reached through an image-base-relative address built in the code, so the address does not appear as an operand.

## Open questions

? which terrain types carry the flag: the rows of the table decide, the code only tests bit 7.
