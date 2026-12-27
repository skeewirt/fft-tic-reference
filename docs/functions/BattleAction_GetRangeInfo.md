# BattleAction_GetRangeInfo

- **Address:** `0x140281C24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAction_GetRangeInfo(const void *action, uint8_t *out_flags)`
- **Callers:** BattleAct_BuildResult, Battle_ExecuteSecondaryAction
- **Callees:** AbilityAction_GetRecord, BattleRange_ApplyShape, BattleRange_PickRandomTile, sub_140280170

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses how an action acquires its range and area: the item path for the item-like command kinds and the ability record path otherwise, filling the caller flags and returning the range result.

## Behavior

- V: the action command byte is at +1 and is looked up in the command-kind table at 0x14067E010.
- V: the output byte is cleared before any work; it receives the record's byte +5 when the ability path is taken (bytes +3, +4 and +6 are read for the tests below).
- V: for command kinds 0 and 6 and for an ability id below 0x170, the ability record is fetched through AbilityAction_GetRecord.
- V: command kinds 1, 2, 8 and 10 (the mask 0x506), or an ability whose record byte +3 or +6 has bit 0x20, go to sub_140280170 instead of BattleRange_ApplyShape.
- V: sub_140280170 flags one tile only: the unit the action reaches (a projectile, an arc or a plain strike by the acting unit's weapon), with bit 0x80 of its tile record's byte 5.
- V: the ability path calls BattleRange_ApplyShape and returns its result; -1 means nothing could be marked.
- V: when the record's byte +4 has bit 0x08 and g_BattleSimulating is 0, BattleRange_PickRandomTile is called before returning.
- I: the mask 0x506 covers the command kinds that carry an item or a throw rather than an ability row.
- V: its callers are the action's resolve (BattleAct_BuildResult, which the AI's trial of each action also runs: Ai_SimulateActionOnTargets) and the forecast of a secondary action (Battle_ExecuteSecondaryAction).

## State touched

- Calls: [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [BattleRange_ApplyShape](BattleRange_ApplyShape.md), [BattleRange_PickRandomTile](BattleRange_PickRandomTile.md), [sub_140280170](sub_140280170.md)

## Referenced by

- Called by: [BattleAct_BuildResult](BattleAct_BuildResult.md), [Battle_ResolveReaction](Battle_ResolveReaction.md)
- Observed behaviours: [AbilityActionFlagBits](../behaviors/AbilityActionFlagBits.md), [AbilityAreaIsBuiltInOnePlace](../behaviors/AbilityAreaIsBuiltInOnePlace.md)
- Reads tables: [CommandKind](../tables/CommandKind.md)

## Notes

Whole function read (193 bytes). The command table index and the 0x170 test are its two sites of interest.

The unit record fields named here (+0x4F, +0x50, +0x51, +0x63, +0x1EE) are read through absolute addresses (g_PreviewUnitTable plus the offset, e.g. byte_141853D2F for +0x4F), and the bit 0x80 tests as shifts by 7 or sign tests, so the numbers do not appear as operands. Bit 0x80 of byte 5 is set by the functions it calls, not here.

## Open questions

None recorded.
