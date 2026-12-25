# BattleUnitMountLinkByte

- **Kind:** observed behaviour
- **Scope:** engine (battle unit records, riding)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_SetTile](../functions/Unit_SetTile.md), [Battle_MoveRangeSetup](../functions/Battle_MoveRangeSetup.md), [Battle_IsTileOccupied](../functions/Battle_IsTileOccupied.md), [Unit_GetReachHeight](../functions/Unit_GetReachHeight.md), [Unit_FindChargeToCancel](../functions/Unit_FindChargeToCancel.md), [MoveFind_ApplyTrap](../functions/MoveFind_ApplyTrap.md), [Formula_EarthFloatAndAffinity](../functions/Formula_EarthFloatAndAffinity.md), [sub_140281A64](../functions/sub_140281A64.md), [Ai_BuildReachRows](../functions/Ai_BuildReachRows.md), [Ai_LeavesUnitOut](../functions/Ai_LeavesUnitOut.md), [sub_14038CA28](../functions/sub_14038CA28.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Unit record byte +0x1B4 links a rider and its mount by slot: 0x80 + the mount's slot on the rider, 0x40 + the rider's slot on the mount, 0 for neither. Readers take the slot from the low 5 bits.

## Behavior

- V: Unit_SetTile writes both halves (0x1402719F8, 0x140271A12; the mount's half only when its slot is below 21) and clears the partner's byte when a unit leaves a link (0x1402719E5).
- V: the unit builders write 0 into the byte of the record they build.
- V: readers mask the slot with 0x1F, so slots up to 31 fit beside the two flags.
- V: one reader, Ai_LeavesUnitOut, masks it with 0x0F (0x140321799): a mount in record 16..20 is read as record 0..4.

## Open questions

None recorded.
