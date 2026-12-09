# TerrainTableOnlyTheHarmfulBitIsRead

- **Kind:** observed behaviour
- **Scope:** engine (terrain properties table, 128 bytes)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BTurn_QueueTerrainPoison](../functions/BTurn_QueueTerrainPoison.md), [BattleRange_MarkRing](../functions/BattleRange_MarkRing.md), [BattleRange_ApplyShape](../functions/BattleRange_ApplyShape.md), [BattleAction_ReleaseCharged](../functions/BattleAction_ReleaseCharged.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The terrain properties table has two halves of 64 bytes indexed by the tile's terrain type (tile byte & 0x3F): an ability id per type and a flag byte per type. Of the flag byte only bit 7 is ever read.

## Behavior

- V: the first half is read by ten routines (BUi_CommandAddonFillActionMenu, BattleRange_MarkRing, BattleRange_ApplyShape, sub_140281488, BattleAction_ReleaseCharged, Battle_ResolveAction, Unit_GetGeomancyAbility, sub_1403351FC, sub_1403888D8, sub_140389554), all indexing with the tile byte & 0x3F; Battle_ResolveAction compares the byte with 0x170, the two AI routines compare it with the ability id of the action under study.
- V: the flag half has one reader, BTurn_QueueTerrainPoison, which tests only bit 7 (signed compare with zero). Bits 0..6 of all 64 flag bytes are read by nothing.
- V: no data pointer reaches the table (a scan of the read-only and initialised data found none).

## Open questions

None recorded.
