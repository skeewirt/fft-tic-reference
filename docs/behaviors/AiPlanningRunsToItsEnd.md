# AiPlanningRunsToItsEnd

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_UnitTurnStep](../functions/Ai_UnitTurnStep.md), [Battle_AITurnRun](../functions/Battle_AITurnRun.md), [Ai_PlanStart](../functions/Ai_PlanStart.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The AI's planning is written to stop for a frame and go on later (return -1, byte_141873063), but in this version nothing in it ever stops: each plan runs to its end within one call.

## Behavior

- V: the functions keep their place in globals and test byte_141873063 when called again; Ai_UnitTurnStep sets it when a step returned -1.
- V: the steps at the bottom never return -1: Battle_AITurnRun returns 0 or 1, sub_14027E5D4 always reports that it finished.
- V (seen live 2026-12-17): about 300 calls of these functions in five battles, each run twice from the same memory, ended the same way and none returned -1.

## Open questions

? Battle_AITurnPrepare, the step before, can return -1; whether it ever does was not looked at.
