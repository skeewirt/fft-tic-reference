# Ai_PlanActionTargets

- **Address:** `0x1403883C0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_PlanActionTargets(void)`
- **Callers:** sub_14038C8F8, Ai_CanRemoveStatus
- **Callees:** Ai_ActionWorthOnUnit, Ai_PlanUnitOrTileTargets, Ai_SearchTargetTiles, sub_140388EB4, Ai_PlanUnitPairs, sub_140388E54, sub_140321838, sub_1403218BC, sub_14038B2F8, sub_14038BB1C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Resumable step of the AI's target planning for the current command entry: decides which kinds of targets (self, unit, tile) are tried.

## Behavior

- V: its state byte is byte_141872310 (it returns and resumes across frames).
- V: gate on the entry flag (+16 sign = usable).
- V: flags4 bit 11 (chance-gated): the action is skipped unless the user's share of such actions (byte_141873064, x 128) is at least a random 0..127 (0x14038844F / 0x140388497).
- V: flags4 bit 15 (no target choice): the target is the acting unit itself (mode 6, its own tile) (0x1403884F2); command kind 3 goes through sub_140388EB4.
- V: flags4 bit 14 (reflectable) routes the plan through Ai_PlanUnitPairs (0x140388580).
- V: flags4 bit 12 chooses target mode 6 (aim at a unit) or 5 (aim at a tile) into byte_1418716C6.
- V: flags4 bit 1 (hurts) drops enemy targets for which sub_14038BB1C returns non-zero (0x1403886CE).
- V: entry +16 & 1 sets byte_141872357 bit 1.
- V: at the start of each action it copies the 21 kept units (g_AiKeptUnits, built by Ai_BuildKeptUnits) over the plan's target units g_AiPlanTargetUnits (0x1403884B7), so a unit Ai_PlanStart marked but Ai_BuildKeptUnits did not keep is no target of any action.
- V: before its unit-mode pass narrows the target units it saves them 21 bytes on (g_AiPlanTargetUnitsSaved); its state 4 copies them back (0x1403886A6).
- V: it returns 0 at once for an entry whose flag byte (copied to the current action's +0x10) lacks bit 0x80 (tested as the byte's sign, so 0x80 is not an immediate), the mark Ai_SurveyTargets gives a usable action; so every planner that walks the command row (sub_14038C8F8 over all 34 entries, sub_14038BC00 picking a random marked one) plans only usable actions.

## State touched

- Calls: [Ai_ActionWorthOnUnit](Ai_ActionWorthOnUnit.md), [Ai_PlanUnitOrTileTargets](Ai_PlanUnitOrTileTargets.md), [Ai_SearchTargetTiles](Ai_SearchTargetTiles.md), [sub_140388EB4](sub_140388EB4.md), [Ai_PlanUnitPairs](Ai_PlanUnitPairs.md)
- Reads: [g_AiCurrentAction](../globals/g_AiCurrentAction.md), [g_AiChanceGatedShare](../globals/g_AiChanceGatedShare.md)
- Writes: [g_AiTargetMode](../globals/g_AiTargetMode.md)

## Referenced by

- Called by: [Ai_CanRemoveStatus](Ai_CanRemoveStatus.md)

## Notes

Name is ours.

## Open questions

? what sub_14038BB1C and Ai_PlanUnitPairs test in full.
