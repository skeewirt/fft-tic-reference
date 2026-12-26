# CodeThatGoesOverAnActionsTargetsWorksWithSixteen

- **Kind:** observed behaviour
- **Scope:** engine (battle action results)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md), [SceneUnit_BuildStrikeRecord](../functions/SceneUnit_BuildStrikeRecord.md), [BattleAct_SetupEffect](../functions/BattleAct_SetupEffect.md), [BattleAct_EndStep](../functions/BattleAct_EndStep.md), [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md), [EffectScript_OpRunTargetTimeline](../functions/EffectScript_OpRunTargetTimeline.md), [EffectScriptCtx_Alloc](../functions/EffectScriptCtx_Alloc.md), [BattleMsg_PopQueue](../functions/BattleMsg_PopQueue.md), [ActionResultSummary](../structs/ActionResultSummary.md), [EffectRequest](../structs/EffectRequest.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every list of an action's targets behind the first one has 16 places. The readers trust the count, and the AI's reader trusts an end byte that a full list does not have.

## Behavior

- V: a result is worked out for every unit in the area, then the first 16 of the list are kept; damage, statuses, messages and labels go to those only.
- V: with exactly 16 targets Ai_SimulateActionOnTargets reads on behind the list: the byte +0x12 of the summary, usually 0, is taken as the unit in record 0, whose result is applied once more in the trial (the game's own code, run by itself, did so).
- V: an effect runs a script context for each target. With the pool of contexts empty, the list of running contexts is lost and the effect ends.
- V: messages are queued up to 18 lines a target in a queue of 16 entries, taken from its end: what comes last is shown first, and what does not fit is dropped.
- V: the action preview (BattleTask_ActorForecastPanel) works out one unit and has no list of targets.

## Notes

See also AnActionAppliesToAtMostSixteenTargets.

## Open questions

None recorded.
