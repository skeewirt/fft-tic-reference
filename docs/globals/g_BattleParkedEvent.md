# g_BattleParkedEvent

- **Kind:** global
- **Address:** `0x142FF8274`
- **Area:** [Event system](../areas/event-system.md)
- **Type:** `u32`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The event number a probe of the battle's end check (BattleMsg_Dispatch kind 8, mode 2) parked: the event a trigger row fired (scene variable 39 is put back), or 400 / 402 / 401 for the defeat, the victory and the start. Its caller then tests that event's map word and makes the mode-0 call that starts it.

## Behavior

- V: written only by BattleMsg_Dispatch (four sites, kind 8 in mode 2: the row's event from scene variable 39, or the constants 400, 401, 402).
- V: read by BattleTurn_EventCheck, BattleTurn_EndEventCheck and the battle frame update sub_140210AF0, each as the index into g_BattleMapWords.

## Referenced by

- Read by: [BattleTurn_EndEventCheck](../functions/BattleTurn_EndEventCheck.md), [BattleTurn_EventCheck](../functions/BattleTurn_EventCheck.md)

## Open questions

None recorded.
