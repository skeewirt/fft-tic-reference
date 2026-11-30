# ReactionsFireAtBravePercent

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle formulas](../areas/formulas.md)
- **Affects:** [Rng_Percent](../functions/Rng_Percent.md), [Reaction_RollOnHpDamage](../functions/Reaction_RollOnHpDamage.md), [Reaction_RollAtCritical](../functions/Reaction_RollAtCritical.md), [Reaction_RollOnFormulaValue](../functions/Reaction_RollOnFormulaValue.md), [Reaction_RollOnMpCost](../functions/Reaction_RollOnMpCost.md), [Reaction_RollResultReactions](../functions/Reaction_RollResultReactions.md), [Reaction_PickOnHit](../functions/Reaction_PickOnHit.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Every reaction passive fires with a chance equal to the reacting unit's Brave: each one calls Rng_Percent(100, Brave), which fails when (15-bit random x 100) >> 15 reaches Brave. No roll in a forecast.

## Behavior

- V (code read): the 100 is an operand at 8 places: mov ecx, 64h in BattleAction_BuildReaction (0x140282D2F, First Strike), Reaction_RollOnHpDamage (0x14030BE3F), Reaction_RollAtCritical (0x14030BE99), Reaction_RollOnFormulaValue (0x14030BDE9), Reaction_RollOnMpCost (0x14030BED5) and Reaction_RollResultReactions (0x14030BD53, 0x14030BD8F), and lea ecx, [rdi+64h] (0x14030BCCD) for Mana Shield.
- V (seen live 2026-11-30, a trace of a random battle with the range set to 1 for a test): an attack on a unit with Counter (+0x96 bit 0x08) reached Reaction_PickOnHit, then Reaction_RollOnFormulaValue with id 442 and flag 0x10, which called Rng_Percent(1, Brave 46); the counter followed (the attacker lost 12 HP).
- I: Speechcraft, Formula_99 and the Rush formula also roll against Brave, as their own rules.

## Open questions

None recorded.
