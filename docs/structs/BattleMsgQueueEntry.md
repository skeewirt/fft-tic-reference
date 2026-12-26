# BattleMsgQueueEntry

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 16 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One line waiting to be shown after an action: what kind, which unit, and a value.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="kind"></a>`0x0` | kind | `uint8` | V | The kind of message (BattleMsg_Dispatch). |
| <a id="unit"></a>`0x1` | unit | `uint8` | V | The battle slot it is about. |
| <a id="unused_2"></a>`0x2` | unused_2 | `uint8[6]` | V | Neither written nor read. |
| <a id="value"></a>`0x8` | value | `uint64` | V | The number or id the message names. |

## Behavior

- V: the queue g_BattleMsgQueue has 16 entries and is emptied from its end.

## Referenced by

- Global instances: [g_BattleMsgQueue](../globals/g_BattleMsgQueue.md)

## Open questions

None recorded.
