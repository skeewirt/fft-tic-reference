# BattleAction_BuildUnitRequest

- **Address:** `0x140283280`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int BattleAction_BuildUnitRequest(void *unit, uint8_t command, uint16_t action, int reach_check)`
- **Callers:** BattleAction_BuildReaction, BattleAction_ReleaseCharged
- **Callees:** BattleRange_MarkRing, BattleAction_ApplyRequest

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a unit's action request aimed at the unit in g_BattleActorSlot (the turn's acting unit): the request a reaction's strike is built from, with an optional check that the target stands within the unit's reach.

## Behavior

- V: the unit's action request is at unit +0x1A0; the command byte goes to +1 and the action word to +2.
- V: the request is aimed at the unit in g_BattleActorSlot: +0xA = 5 (a unit is the target), +0xB = that slot, +0xC / +0x10 /
  +0xE = that unit's x, y and layer (its +0x4F, +0x50, +0x51 bit 7).
- V: with the last argument non-zero it first calls BattleRange_MarkRing on the request and returns -1 when the ring answers
  -1, 2 or 3; it returns -2 when the target unit's tile is not marked in the ring (tile byte +5 bit 0x40): the target is out
  of the request's reach.
- V: then BattleAction_ApplyRequest builds the action, with the unit's byte +0x18D kept round the call; an answer of -1, 2
  or 3 returns -3, any other 0.
- V: its callers are BattleAction_BuildReaction (0x140282DAF) and BattleAction_ReleaseCharged (0x140283014 and
  0x140283143, the pending reaction's strike, with the reach check on): a reaction built here goes at the unit in
  g_BattleActorSlot, the turn's acting unit, and only when that unit stands within the reacting unit's reach.

## State touched

- Calls: [BattleRange_MarkRing](BattleRange_MarkRing.md), [BattleAction_ApplyRequest](BattleAction_ApplyRequest.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)
- Writes: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md)

## Referenced by

- Called by: [BattleAction_ReleaseCharged](BattleAction_ReleaseCharged.md), [Battle_PreviewUnitAction](Battle_PreviewUnitAction.md)

## Notes

Whole function read (2026-12-21).

## Open questions

None recorded.
