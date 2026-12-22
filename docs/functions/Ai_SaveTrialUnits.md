# Ai_SaveTrialUnits

- **Address:** `0x14038AED4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Ai_SaveTrialUnits(int mode)`
- **Callers:** Battle_AITurnRun
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Saves the parts of every battle unit that a trial run may change.

## Behavior

- V: mode 0 saves 70 bytes a unit into g_AiLookAheadBuffer (HP, MP, statuses, tile, CT and the action state among them) and 20 bytes into g_AiLookAheadSave20; mode 1 saves a short 8-byte form into g_AiLookAheadSave8.
- V: the pending reaction word (+0x1CE) is not in it: the words the simulated reaction picks leave stay on the units until an action's start clears them (BattleAct_BeginAction).

## Referenced by

- Called by: [Battle_AITurnRun](Battle_AITurnRun.md)

## Notes

Name is ours. Ai_RestoreTrialUnits puts the bytes back.

## Open questions

None recorded.
