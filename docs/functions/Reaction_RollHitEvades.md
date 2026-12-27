# Reaction_RollHitEvades

- **Address:** `0x14030AFEC`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Reaction_RollHitEvades(void)`
- **Callers:** Battle_ResolveAction
- **Callees:** Unit_HasStatusGroup, Unit_GetActionGateState, Rng_Percent, Item_GetRecord

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Before an action's formula runs on a target: the reactions that make the action miss outright (Reflect, Shirahadori, Archer's Bane), each with its roll.

## Behavior

- V: does nothing while a reaction resolves (g_BattleStateGate not 0), for formulas 7 and 106 (the word at 0x1407B0788), and when the word at 0x1407B0768 is set while 0x1407B076A is 0.
- V: Reflect: the target (g_BattleActingUnit) has +0x65 bit 0x02, that word is 0, the effect type is not 21 and the action's flag byte 0x1407B0799 has bit 0x80: the result's reaction word (+0x10) becomes 440 with the ability at +0x28, the hit chance (+0x2C) and the hit byte 0, the miss reason 9. No roll.
- V: else, with no reaction written yet, no status of group 4 on the target and Unit_GetActionGateState 0: with passive byte +0x97 bit 0x04 (Shirahadori, 451) and the action's flag byte 0x1407B079A bit 0x10; or with bit 0x02 (Archer's Bane, 452), the flag byte 0x1407B0797 bit 0x20 and a weapon of item category 11 or 12 (crossbow, bow).
- V: for either, the hit chance shown (+0x2C) becomes 100 - Brave (+0x2B). Outside a trial run Rng_Percent(100, Brave) is called; 0 writes the reaction's id at +0x10, clears the hit byte and sets the miss reason to 11 or 4.

## State touched

- Calls: [Unit_HasStatusGroup](Unit_HasStatusGroup.md), [Unit_GetActionGateState](Unit_GetActionGateState.md), [Rng_Percent](Rng_Percent.md), [Item_GetRecord](Item_GetRecord.md)
- Reads: [g_BattleActingUnit](../globals/g_BattleActingUnit.md), [g_BattleActionBlock](../globals/g_BattleActionBlock.md), [g_BattleContextGate](../globals/g_BattleContextGate.md), [g_BattleStateGate](../globals/g_BattleStateGate.md)
- Writes: [g_BattleActionBlock](../globals/g_BattleActionBlock.md)

## Referenced by

- Called by: [Battle_ResolveAction](Battle_ResolveAction.md), [sub_1403099B0](sub_1403099B0.md)
- Observed behaviours: [AbilityActionFlagBits](../behaviors/AbilityActionFlagBits.md)

## Notes

Was sub_14030AFEC. A target with both passives rolls for Shirahadori alone, also when the action's flag does not allow it.

## Open questions

? what the words 0x1407B0768 and 0x1407B076A hold.
