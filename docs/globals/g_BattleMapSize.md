# g_BattleMapSize

- **Kind:** global
- **Address:** `0x140C6AD6A`
- **Type:** `uint8[2]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Battle map width (byte 0) and height (byte 1) in tiles; every range builder bounds its loops by them.

## Referenced by

- Observed behaviours: [BattleMapHoldsTwoLevelsOf256Tiles](../behaviors/BattleMapHoldsTwoLevelsOf256Tiles.md), [TileNumberLevelEntersThreeWays](../behaviors/TileNumberLevelEntersThreeWays.md)
- Read by: [BattleRange_ClearWithin2](../functions/BattleRange_ClearWithin2.md), [BattleRange_MarkArcReach](../functions/BattleRange_MarkArcReach.md), [BattleRange_MarkAttack](../functions/BattleRange_MarkAttack.md), [BattleRange_MarkTileInBand](../functions/BattleRange_MarkTileInBand.md), [BattleRange_MarkWeaponReach](../functions/BattleRange_MarkWeaponReach.md), [BattleRange_SpreadDiamond](../functions/BattleRange_SpreadDiamond.md), [Battle_MoveRangeSetup](../functions/Battle_MoveRangeSetup.md)

## Open questions

None recorded.
