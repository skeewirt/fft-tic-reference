# Ai_RestoreTrialUnits

- **Address:** `0x14038B104`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Ai_RestoreTrialUnits(int mode)`
- **Callers:** Battle_AITurnRun
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts back what Ai_SaveTrialUnits saved.

## Behavior

- V: the same two modes and the same bytes as Ai_SaveTrialUnits; Battle_AITurnRun calls it with mode 0 at its end and whenever a trial is dropped, and with mode 1 when it goes on with a trial begun earlier.

## Referenced by

- Called by: [Battle_AITurnRun](Battle_AITurnRun.md)
- Observed behaviours: [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

Name is ours.

## Open questions

None recorded.
