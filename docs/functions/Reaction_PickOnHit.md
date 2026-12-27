# Reaction_PickOnHit

- **Address:** `0x14030BBA8`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Reaction_PickOnHit(void)`
- **Callers:** Battle_ApplyActionResult
- **Callees:** Formula_ReactionPrecheck, Reaction_RollOnFormulaValue, Reaction_RollOnMpCost

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks the one reaction the target (g_BattleActingUnit) rolls for when a result is applied, from its reaction bits.

## Behavior

- V: nothing when the stored formula id (g_FormulaBlock +0x18) is 7 or Formula_ReactionPrecheck returns non-zero.
- V: the first bit set, in this order, picks the reaction id and the formula flag bit passed in dl: +0x94 bits 0x10 Vanish (425), 0x08 Vigilance (426), 0x04 Dragonheart (427), 0x01 Bravery Surge (429) with dl 0x10; +0x95 bit 0x80 Faith Surge (430) and +0x96 bit 0x80 Absorb MP (438) go to Reaction_RollOnMpCost; +0x95 0x02 Counter Tackle (436) with 0x10, 0x01 Nature's Wrath (437) with 0x80; +0x96 0x08 Counter (442) with 0x10; +0x95 0x04 Magick Counter (435) with 0x40; each of these with a flag goes to Reaction_RollOnFormulaValue; with none of the bits nothing happens.
- I: the reaction names are nxd Ability rows 425..442.

## State touched

- Calls: [Formula_ReactionPrecheck](Formula_ReactionPrecheck.md), [Reaction_RollOnFormulaValue](Reaction_RollOnFormulaValue.md), [Reaction_RollOnMpCost](Reaction_RollOnMpCost.md)

## Referenced by

- Observed behaviours: [AbilityActionFlagBits](../behaviors/AbilityActionFlagBits.md), [AnActionAppliesToAtMostSixteenTargets](../behaviors/AnActionAppliesToAtMostSixteenTargets.md), [OnHitReactionsAreChosenBeforeTheHitTest](../behaviors/OnHitReactionsAreChosenBeforeTheHitTest.md), [OneOnHitReactionIsPickedByBitOrder](../behaviors/OneOnHitReactionIsPickedByBitOrder.md), [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md), [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

Read whole in IDA (2026-11-30); was sub_14030BBA8. Crosscheck: bit 0x80 of +0x95 and +0x96 is a sign test; g_FormulaBlock +0x18 is the absolute byte 0x1407B0788.

## Open questions

None recorded.
