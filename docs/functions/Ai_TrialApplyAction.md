# Ai_TrialApplyAction

- **Address:** `0x14038AB28`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 Ai_TrialApplyAction(uint8_t *request)`
- **Callers:** Battle_AITurnRun
- **Callees:** Ai_SimulateActionOnTargets

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resolves one action inside a trial run and says whether the trial may go on.

## Behavior

- V: sets byte_14187235A to 0xFF and, for the acting unit's own first action, opens the count (byte_14187235A, word_141872358 and byte_141873066 to 0), then calls Ai_SimulateActionOnTargets(request, 0).
- V: answers 1 when nothing was counted (byte_14187235A still 0xFF: an action other than the plan's own), 1 when byte_141873066 and byte_14187235A are not 0, after writing the average hit chance (word_141872358 / byte_14187235A) into the plan's second byte, else 0. Battle_AITurnRun drops the trial on 0.
- V: byte_14187235A counts every result scored while the count is open, the reactions' too.

## State touched

- Calls: [Ai_SimulateActionOnTargets](Ai_SimulateActionOnTargets.md)

## Referenced by

- Called by: [Battle_AITurnRun](Battle_AITurnRun.md)

## Notes

Name is ours.

## Open questions

None recorded.
