# g_BattleMsgQueueCount

- **Kind:** global
- **Address:** `0x142FCF864`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `int`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The number of entries in the deferred battle message queue, at most sixteen.

## Behavior

- V: the producer stops at 0x10 and the consumer decrements it.

## Referenced by

- Read by: [BattleMsg_PopQueue](../functions/BattleMsg_PopQueue.md)
- Written by: [BattleMsg_PopQueue](../functions/BattleMsg_PopQueue.md), [BattleMsg_QueueTargetResults](../functions/BattleMsg_QueueTargetResults.md)

## Open questions

None recorded.
