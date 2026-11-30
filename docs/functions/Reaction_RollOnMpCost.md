# Reaction_RollOnMpCost

- **Address:** `0x14030BEB4`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Reaction_RollOnMpCost(int16 reaction)`
- **Callers:** Reaction_PickOnHit
- **Callees:** Rng_Percent

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Brave roll of Faith Surge and Absorb MP: only for an action that cost MP.

## Behavior

- V: nothing when the action's MP cost (g_AbilityMpCost) is 0.
- V: outside a forecast it rolls Rng_Percent(100, Brave of g_BattleActingUnit) (mov ecx, 64h at 0x14030BED5); on 0 or in a forecast it stores the reaction id at block word +16 and the MP cost at block word +40.

## State touched

- Calls: [Rng_Percent](Rng_Percent.md)

## Referenced by

- Called by: [Reaction_PickOnHit](Reaction_PickOnHit.md)
- Observed behaviours: [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

Read whole in IDA (2026-11-30); was sub_14030BEB4.

## Open questions

None recorded.
