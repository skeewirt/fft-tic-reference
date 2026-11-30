# g_ActionExp

- **Kind:** global
- **Address:** `0x1407B078A`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `uint8`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The largest EXP the current action earned over its targets (g_FormulaBlock +0x1A): BattleResult_RaiseActionExp raises it, Battle_AwardUnitJp adds it to the actor's EXP and gives JP only when it is not 0.

## Behavior

- V: BattleResult_RaiseActionExp stores its EXP here only when larger (0x14030C1BA, after a signed word compare).
- V: Battle_AwardUnitJp reads it at 0x1402834ED (EXP) and 0x14028357D (the JP gate).

## Open questions

None recorded.
