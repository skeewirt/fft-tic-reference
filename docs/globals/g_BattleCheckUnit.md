# g_BattleCheckUnit

- **Kind:** global
- **Address:** `0x1407DC494`
- **Area:** [Event system](../areas/event-system.md)
- **Type:** `u32`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The unit (battle record 0..20, 255 = none) the battle's trigger conditions refer to: kind 8 stores its unit here once its first guards pass, and BattleEventCond_Eval reads it for the conditions that name the checked unit.

## Behavior

- V: written by BattleMsg_Dispatch (kind 8, its third argument), by EventScript_Run just before its own call of SceneTransition_CheckTables, and by EventState_SaveRestore (the event state copy, which also reads it).
- V: BattleEventCond_Eval reads it; condition 0x0B is the one that uses it. When it is not 255 it takes the unit's record in the preview unit table (a value above 20 gives none).

## Referenced by

- Observed behaviours: [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md)
- Written by: [Battle_CheckEventsForNoUnit](../functions/Battle_CheckEventsForNoUnit.md)

## Open questions

None recorded.
