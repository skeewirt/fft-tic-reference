# AStealOnTheCastersOwnSideDoesNothing

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Formula_38_StealEquipment](../functions/Formula_38_StealEquipment.md), [Action_PickTargetEquipment](../functions/Action_PickTargetEquipment.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A steal aimed at a unit of the caster's own side forecasts '??%' and takes nothing: Formula_38_StealEquipment never runs for that target, neither in the forecast nor when the action is carried out.

## Behavior

- V (seen live 2026-12-14, a tested limit): Steal Accessory (ability 114, formula 38) aimed by a party unit at another party unit showed '??%' for both percentages and took nothing; a breakpoint on the instruction after Formula_38_StealEquipment's call of Action_PickTargetEquipment was not hit for the forecast nor for the action itself.
- V (seen live): the same with the target's team bits (+0x05 >> 4) written to the enemy side, and with the target Charmed (status 34).
- V (seen live): an enemy unit whose +0x05 bit 0x08 was set (its commands are then given by the player) aimed at the same party unit: the formula ran, and the forecast read a hit percent (46 % and 57 % in two tries) with 'Stolen'.
- ?: where the target is left out before the formula: not found (Battle_ResolveAction's pre-check Reaction_RollHitEvades does not test the side).

## Open questions

None recorded.
