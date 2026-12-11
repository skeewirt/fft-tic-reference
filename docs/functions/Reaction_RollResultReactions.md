# Reaction_RollResultReactions

- **Address:** `0x14030BC64`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Reaction_RollResultReactions(void)`
- **Callers:** Battle_ApplyActionResult
- **Callees:** Formula_ReactionPrecheck, Rng_Percent

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

When a result is applied, rolls the target's reactions that work on the HP result itself: Mana Shield (445), Cup of Life (444) and Soulbind (446).

## Behavior

- V: nothing when the stored formula id (g_FormulaBlock +0x18) is 7 or Formula_ReactionPrecheck returns non-zero.
- V: target byte +0x96 bit 0x01 (Mana Shield): when the HP damage (block word +6) and the target's MP (+0x34) are not 0, outside a forecast, and Rng_Percent(100, Brave +0x2B) returns 0: the HP damage is added to the MP damage (word +10), capped at 999 (mov eax, 3E7h at 0x14030BCF5); block byte +39 gets bit 0x20 (and loses 0x80 / 0x20 first), reaction 445 goes to word +16 and the HP damage becomes 0.
- V: else bit 0x02 (Cup of Life): the overflow = heal (word +8) + HP (+0x30) - max HP (+0x32); when it is above 0 and (in a forecast, or Rng_Percent(100, Brave) returns 0): reaction 444 with the overflow in word +40.
- V: else +0x97 bit 0x80 (Soulbind): when the HP damage is not 0 and (in a forecast, or the same roll returns 0): reaction 446 with (damage + 1) / 2 in word +40.

## State touched

- Calls: [Formula_ReactionPrecheck](Formula_ReactionPrecheck.md), [Rng_Percent](Rng_Percent.md)

## Referenced by

- Observed behaviours: [ReactionsFireAtBravePercent](../behaviors/ReactionsFireAtBravePercent.md)

## Notes

Read whole in IDA (2026-11-30). Reaction_PreviewOnHit holds the same Mana Shield step (reaction 445, the same 999 cap at 0x14030B9CD) for its own path. The reaction names are nxd Ability rows 444..446. Crosscheck: block +0x18 (the formula id) is the byte at 0x1407B0788, a RIP-relative operand; the Soulbind bit 0x80 is a sign test of the byte.

## Open questions

? what the executor does with word +40 for Cup of Life and Soulbind (sub_1403095E4 was not read here).
