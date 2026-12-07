# g_ActionTargetCount

- **Kind:** global
- **Address:** `0x1407B078F`
- **Type:** `battle action data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

uint8 (g_FormulaBlock +0x1F): the number of targets of the action being built. BattleAct_BuildResult stores the count Battle_BuildTargetList returns before it resolves the targets (0x140281ED0) and the count of the target list after the loop (0x140281FA6); Formula_KnockbackCalc pushes a target back only when it is 1; Formula_56_StatusOnlyApplication takes its address

## Open questions

None recorded.
