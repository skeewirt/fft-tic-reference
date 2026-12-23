# g_BattleActionPhase

- **Kind:** global
- **Address:** `0x142FCE87C`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `int32`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which part of a unit's action the battle task is in: 0 First Strike (BattleAction_BuildReaction), 1 the unit's own action (BattleAct_BeginAction), 2 the pending reactions (BattleAction_ReleaseCharged), 3 done.

## Behavior

- V: sub_140206344 runs the part the phase names; a part that starts nothing adds 1 (0x1402066EE) and the loop goes on while the phase is at most 2; it returns 1 when something starts, else 0.
- V: BattleAction_Kickoff, when an action has ended: phase 0 ends the action at once (BattleAction_AwardAndClear: a First Strike that fired cancels the unit's own action), else 1 -> 2 (2 stays 2) and sub_140206344 runs again; when it starts nothing the action ends (BattleAction_AwardAndClear).
- V: sub_140210AF0 resets it to 0 (0x1402121F7) before an action; Battle_SaveCapture and Battle_RestoreCapture save and restore it; BattleAct_SetupEffect and BattleAct_NoEffectStep test it.
- V (seen live 2026-12-12, one attack): 0 -> 1 (no First Strike), 1 -> 2 (BattleAction_Kickoff after the attack), 2 -> 3 (the release found nothing to start), 3 -> 0 at the next action.
- V (seen live 2026-12-12): BattleAction_ReleaseCharged cleared a unit's pending Counter Tackle and returned -1 (it failed to build it); the phase went 2 -> 3, so a pending reaction of any other unit would not have played in that action.

## Notes

Named from its readers and writers (2026-12-12).

## Open questions

None recorded.
