# Reaction_RollOnHpDamage

- **Address:** `0x14030BE18`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void Reaction_RollOnHpDamage(int16_t reactionId)`
- **Callers:** Battle_ApplyActionResult (the reaction chain: ids 422, 423, 424, 428, 439, 441)
- **Callees:** Rng_Percent

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The Brave roll that decides whether a reaction fires; on success it stores the reaction id and the amount the reaction acts on in the action block.

## Behavior

- V: runs only when the action block's flag byte +39 has bit 7 set (the result may be reacted to).
- V: in a simulation (g_BattleSimulating non-zero) it passes without a roll; otherwise it rolls Rng_Percent(100, unit byte +0x2B) on the unit at g_BattleActingUnit and passes on the roll's failure value as the code is written (the helper's polarity was not read; I: the Brave percent roll).
- V: on a pass it copies the block's word +6 (the HP result) to word +40 and stores the reaction id at word +16.
- V (2026-11-30): Rng_Percent returns 1 when (15-bit random x 100) >> 15 reaches the threshold, so the reaction fires on 0: with probability Brave %. The 100 is the mov ecx, 64h before the call.

## State touched

- Calls: [Rng_Percent](Rng_Percent.md)
- Reads: [UnitWorkRecord.passive_bits](../structs/UnitWorkRecord.md#passive_bits)

## Referenced by

- Observed behaviours: [AfterDamageReactionChain](../behaviors/AfterDamageReactionChain.md), [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

Read 2026-11-10: 78 bytes, read whole. Behaviour: AfterDamageReactionChain.

## Open questions

None.
