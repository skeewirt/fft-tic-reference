# Reaction_RollOnFormulaValue

- **Address:** `0x14030BDC0`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Reaction_RollOnFormulaValue(int16 reaction, uint8 flag)`
- **Callers:** Reaction_PickOnHit
- **Callees:** Rng_Percent

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Brave roll of a reaction Reaction_PickOnHit chose, for a hit whose ability carries the reaction's flag bit.

## Behavior

- V: nothing when the formula block byte +6 is 21 or the ability flag byte (0x1407B079A) does not have the bit in dl.
- V: outside a forecast it rolls Rng_Percent(100, Brave of g_BattleActingUnit) (mov ecx, 64h at 0x14030BDE9); on 0 (probability Brave %) or in a forecast it stores the reaction id at block word +16 and the formula word +8 at block word +40.

## State touched

- Calls: [Rng_Percent](Rng_Percent.md)

## Referenced by

- Called by: [Reaction_PickOnHit](Reaction_PickOnHit.md)
- Observed behaviours: [OnHitReactionsAreChosenBeforeTheHitTest](../behaviors/OnHitReactionsAreChosenBeforeTheHitTest.md), [OneOnHitReactionIsPickedByBitOrder](../behaviors/OneOnHitReactionIsPickedByBitOrder.md), [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

Read whole in IDA (2026-11-30); was sub_14030BDC0.

## Open questions

None recorded.
