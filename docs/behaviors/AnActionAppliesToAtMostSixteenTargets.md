# AnActionAppliesToAtMostSixteenTargets

- **Kind:** observed behaviour
- **Scope:** engine (battle action results)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md), [Battle_BuildTargetList](../functions/Battle_BuildTargetList.md), [BattleAct_NoEffectStep](../functions/BattleAct_NoEffectStep.md), [Battle_ApplyActionResult](../functions/Battle_ApplyActionResult.md), [Reaction_PickOnHit](../functions/Reaction_PickOnHit.md), [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An action is worked out for every unit on its marked tiles (up to 21), but only the first 16 of the list go into the result record that the action is applied and shown from.

## Behavior

- V: Battle_BuildTargetList fills a 21-slot list; BattleAct_BuildResult calls Battle_ResolveAction for each of its 21 places that holds a slot.
- V: it then copies 16 bytes of the list to 0x14186B030 (0x140281EEA) and into the result record at +2..+17, and writes the number of those that are not 0xFF to +1 and to g_ActionTargetCount (0x140281F94, 0x140281FA6).
- V: BattleAct_NoEffectStep applies results by walking the record's count and list, and the on-hit reaction is picked inside Battle_ApplyActionResult (Reaction_PickOnHit has no other caller).
- I: so targets past the 16th get no damage or healing, no status, no label and no on-hit reaction. The path with an effect playing was not read to its apply step, and this was not seen in play.
- V: the list is in record order, so the units in the highest records are the ones left out; for cone and line areas it is ordered by distance, so there the farthest are.
- M (the ability data): area 255 (songs 86..92, dances 93..99, ability 168) marks the whole map for one side, and arithmetic skills mark every matching unit of both sides, so an action can reach more than 16 units when that many qualify.

## Open questions

None recorded.
