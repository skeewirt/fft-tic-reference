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
- V: it does not ask Formula_ReactionPrecheck (nor the action kind byte): its caller does, and reaches it only when the precheck answers 0.
- V (seen live 2026-12-12): Auto-Potion (441) on a unit of Brave 100 that took 27 HP damage stored 441 and the parameter 27.

## State touched

- Calls: [Rng_Percent](Rng_Percent.md)
- Reads: [UnitWorkRecord.passive_bits](../structs/UnitWorkRecord.md#passive_bits)

## Referenced by

- Observed behaviours: [AfterDamageReactionChain](../behaviors/AfterDamageReactionChain.md), [ReactionChanceIsBraveRolledOnce](../behaviors/ReactionChanceIsBraveRolledOnce.md), [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

Source: read 2026-11-10. 78 bytes, read whole. Behaviour: AfterDamageReactionChain.

## Open questions

? whether Rng_Percent returns true on success (decides the polarity of the Brave roll).
