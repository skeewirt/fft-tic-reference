# Ai_LeavesUnitOut

- **Address:** `0x140321740`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `BOOL Ai_LeavesUnitOut(int slot)`
- **Callers:** Battle_AITurnPrepare, Ai_SimulateActionOnTargets, Ai_NearestUnit
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether the battle AI leaves a battle unit out of what it considers.

## Behavior

- V: returns 1 when the record's slot byte (+1) is 0xFF, when its status bytes +0x61 bit 0x40 or +0x62 bit 0x01 are set (Crystal, Chest), or when the unit is ridden (+0x1B4 bit 0x40).
- V: otherwise it returns 0 when the unit's side byte (the AI profile's +8, at 0x141872EE0 + 16 x slot) is 0 or its status byte +0x63 has no bit 0x10.
- V: with a non-zero side byte and that bit set it still returns 0 for a rider (+0x1B4 bit 0x80) whose mount's +0x63 has the bit too; else 1.
- V: the mount's slot is taken as +0x1B4 & 0x0F (0x140321799), while the other readers of this byte take 5 bits: a mount in record 16..20 is read as record 0..4, so the bit tested is another unit's.
- I: the bit 0x10 of +0x63 is the Invisible status; the effect of the 4-bit read in play was not observed.

## State touched

- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_AiUnitProfiles](../globals/g_AiUnitProfiles.md)

## Referenced by

- Called by: [Ai_NearestUnit](Ai_NearestUnit.md), [Ai_SimulateActionOnTargets](Ai_SimulateActionOnTargets.md), [Battle_AITurnPrepare](Battle_AITurnPrepare.md)
- Observed behaviours: [BattleUnitMountLinkByte](../behaviors/BattleUnitMountLinkByte.md), [SomeUnitNumbersShareTheirByteWithFlags](../behaviors/SomeUnitNumbersShareTheirByteWithFlags.md)

## Notes

Behavior: BattleUnitMountLinkByte. The record fields are read as absolute addresses (image base plus 0x1853D41 for +0x61 and +0x62 as one word, 0x1853D43 for +0x63, 0x1853E94 for +0x1B4; bit 0x80 is tested as the byte's sign).

## Open questions

None recorded.
