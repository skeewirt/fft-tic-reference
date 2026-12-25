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
- V (2026-12-24): of the battle stats it keeps the base PA / MA / Speed (+0x38..+0x3A) and their totals with CT (+0x3E..+0x41); the equipment bonuses (+0x3B..+0x3D), Move (+0x42) and Jump (+0x43) are not saved, so a trial that changed those would leave them changed.
- V: the pending reaction word (+0x1CE) is not in it: the words the simulated reaction picks leave stay on the units until an action's start clears them (BattleAct_BeginAction).

## Referenced by

- Called by: [Battle_AITurnRun](Battle_AITurnRun.md)
- Observed behaviours: [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

Name is ours. Ai_RestoreTrialUnits puts the bytes back.

## Open questions

None recorded.
