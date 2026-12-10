# BattleMsg_QueueTargetResults

- **Address:** `0x1402055FC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleMsg_QueueTargetResults(SceneObject *target)`
- **Callers:** BattleAct_EndStep (0x140205AAF, once per target of the actor's scene object: target count +0x1A9, unit numbers from +0x1AA, each found with SceneObject_FindByUnitIndex); sub_140210AF0 (0x140212B82, the battle state machine)
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Adds the one-line battle messages of one target's action result to the battle message queue (g_BattleMsgQueue, 16 entries of 16 bytes: code byte, unit byte, value qword at +8; count in g_BattleMsgQueueCount).

## Behavior

- V: the target's battle unit is the scene object's +0x148; nothing is queued when the queue holds 16 entries or the unit's result hit byte (+446, the ActionResult at +0x1BE) is 0.
- V: when result flags +464 have bit 0x10 and the seven dwords at 0x1437A5BC0 are not all 0, one entry of code 52 per non-zero dword (value = its index 0..6).
- V: then, in this order, one entry per result field that is set: code 40 (+466), 39 (+467), 41 (+470), 42 (+471), 43 (+468), 44 (+469), 46 (+460 > 0), 47 (+488 negative), 45 (+464 & 0x180, value the flags word), 29 (+464 & 0x1004, value +450, | 0x8000 when bit 0x1000 is set) and 28 (+464 & 0x10, value +450).
- V: each entry's unit byte is the target unit's +444 (its unit number).
- V: code 29 carries the result's item id (+450, the ActionResult's +0x04) with bit 15 set when +464 has bit 0x1000; I: the consumer then takes only the low eight bits of the id, so item ids of 0x100 and above alias there.
- V: then code 50 for action kinds 37 and 46 (high byte of word_1407B0787), and code 51 for kinds 38..40, when +464 has bit 0x2000 (value the flags word).
- V (seen live 2026-12-09): a status-removing action on a target with nothing to remove reached the call with the hit byte 0; the count stayed 0 (hardware watch on g_BattleMsgQueueCount: reads only).

## State touched

- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)
- Writes: [g_BattleMsgQueue](../globals/g_BattleMsgQueue.md), [g_BattleMsgQueueCount](../globals/g_BattleMsgQueueCount.md)

## Referenced by

- Called by: [BattleAct_EndStep](BattleAct_EndStep.md), [sub_140210AF0](sub_140210AF0.md)

## Notes

The name is ours (IDB: sub_1402055FC; the page sub_1402055FC before 2026-12-09). 943 bytes. BattleAct_EndStep zeroes the count before its target loop (0x140205A82).

## Open questions

The text each code shows (BattleMsg_Dispatch kind 17 picks it); what the seven dwords at 0x1437A5BC0 count.
