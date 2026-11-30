# Reaction_RollAtCritical

- **Address:** `0x14030BE68`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Reaction_RollAtCritical(int16_t reactionId)`
- **Callers:** Battle_ApplyActionResult (the reaction chain: id 434 only)
- **Callees:** Rng_Percent

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The second reaction helper: the same Brave roll as Reaction_RollOnHpDamage, only for a unit with status bit 0x01 at +0x63, and it stores the reaction id without copying the HP result.

## Behavior

- V: requires the unit at g_BattleActingUnit to have mask 0x01 set at byte +0x63 (status 23, Critical; I).
- V: then the same two tests as Reaction_RollOnHpDamage (flag +39 bit 7; no roll in a simulation, else Rng_Percent on unit byte +0x2B) and stores the reaction id at action block word +16 (called with id 434, Bonecrusher).
- V (2026-11-30): Rng_Percent returns 1 when (15-bit random x 100) >> 15 reaches the threshold, so the reaction fires on 0: with probability Brave %. The 100 is the mov ecx, 64h before the call.

## State touched

- Calls: [Rng_Percent](Rng_Percent.md)

## Referenced by

- Observed behaviours: [AfterDamageReactionChain](../behaviors/AfterDamageReactionChain.md), [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

74 bytes, read whole (2026-11-10). Behaviour: AfterDamageReactionChain.

## Open questions

None recorded.
