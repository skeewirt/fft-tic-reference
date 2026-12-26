# Battle_CheckEventsForNoUnit

- **Address:** `0x1402025E0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t Battle_CheckEventsForNoUnit(void)`
- **Callers:** Deployment_Finish, sub_14020E578
- **Callees:** Battle_EnterEventState, BattleMsg_Dispatch

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the battle's event check when no unit's turn stands behind it.

## Behavior

- V: calls Battle_EnterEventState with 1 when the dword 0x1437A62B0 is 0, else 0, then BattleMsg_Dispatch(8, 0, 255, 0, 1, 0): kind 8 in mode 0 with 0xFF for the unit, which goes into g_BattleCheckUnit as 'none'.

## State touched

- Calls: [Battle_EnterEventState](Battle_EnterEventState.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md)
- Writes: [g_BattleCheckUnit](../globals/g_BattleCheckUnit.md)

## Referenced by

- Observed behaviours: [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md)

## Notes

Source: exe code read 2026-12-26. 58 bytes, read whole. g_BattleCheckUnit is written by BattleMsg_Dispatch.

## Open questions

None recorded.
