# OneOnHitReactionIsPickedByBitOrder

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle formulas](../areas/formulas.md)
- **Affects:** [Reaction_PickOnHit](../functions/Reaction_PickOnHit.md), [Formula_ReactionPrecheck](../functions/Formula_ReactionPrecheck.md), [Reaction_RollOnFormulaValue](../functions/Reaction_RollOnFormulaValue.md), [BattleAction_ReleaseCharged](../functions/BattleAction_ReleaseCharged.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Reaction_PickOnHit picks at most one on-hit reaction per result, by a fixed order of the target's reaction bits (unit +0x94..+0x96), behind the gate Formula_ReactionPrecheck; a reaction of the Counter kind then needs the action's flag bit 0x10, an effect type other than 21 and the Brave roll.

## Behavior

- V (code read): Reaction_PickOnHit returns at once when the byte at g_FormulaBlock +0x18 is 7 or Formula_ReactionPrecheck is not 0; then it tests, in this order, +0x94 bits 0x10 / 0x08 / 0x04 / 0x01 (ids 425, 426, 427, 429, flag 0x10), +0x95 bit 0x80 (430, the MP-cost roll), +0x95 bits 0x02 (436, flag 0x10) and 0x01 (437, flag 0x80), +0x96 bit 0x80 (438, MP cost), +0x96 bit 0x08 (442, Counter, flag 0x10), +0x95 bit 0x04 (435, flag 0x40); the first bit set decides.
- V (code read): Reaction_RollOnFormulaValue(id, flag) writes the id to the result block's word +0x10 and the ability word (g_FormulaBlock +8) to +0x28 when the effect type byte (g_FormulaBlock +6) is not 21, the action's flag byte (0x1407B079A, record +6) has the flag bit, and either a forecast runs (g_BattleSimulating) or Rng_Percent(100, Brave at +0x2B) passes.
- V (code read): Formula_ReactionPrecheck takes no arguments (it zeroes r10 itself): 1 while g_BattleStateGate is set, the result of Unit_HasStatusGroup(unit, 4) when that is not 0, 1 when the word at 0x1407B0768 is not 0 and the word at 0x1407B076A is 0, 2 when the unit already has a pending reaction (+0x1CE), else Unit_GetActionGateState.
- V (code read): BattleAction_ReleaseCharged skips the unit at g_BattleActorSlot, and a unit whose pending word is not 440 while Unit_GetActionGateState says it cannot act; the pending word stays set on such a unit.
- V (seen live 2026-12-01, a random battle at Zeklaus Desert; tested limit: Counter's id written to a missed target's result word +0x10 as Reaction_RollOnFormulaValue writes it, on both units): a counter-strike that missed its target let the target's reaction be picked too (Formula_ReactionPrecheck passed while the strike resolved), and that reaction stayed pending (+0x1CE = 442) after the turn's action ended, on the unit whose turn it was.
- V (seen live 2026-12-01): while that counter-strike resolved, g_BattleActorSlot still held the turn's unit (16), g_BattleActionWord read 0 for both the attack and the counter-strike, and every unit's action request (+0x1A0..+0x1AF) read the same as before the strike: no state seen tells the counter-strike from the attack.
- I (seen live 2026-12-01): a unit's Brave written as 0 read 10 again after the next turns (a Brave under 10 is the Chicken state's).
- V (code read): neither Battle_ApplyActionResult nor Reaction_PickOnHit, Formula_ReactionPrecheck or Reaction_RollOnFormulaValue tests that the unit the result is applied to is not the turn's acting unit (g_BattleActorSlot); Battle_ApplyActionResult sets g_BattleActingUnit to the record of the slot it is given and calls Reaction_PickOnHit for it.
- I (seen live 2026-12-01, a random battle at Zeklaus Desert): on an enemy's own turn, Reaction_PickOnHit ran with that enemy as the target, its result's hit byte 0 and the action's flag bit 0x10 set; which of its actions it was was not identified.

## Open questions

? whether the stock game ever leaves a reaction pending this way (both units would need a reaction of the Counter kind, the strike must miss and the Brave roll pass); ? what the words at 0x1407B0768 / 0x1407B076A hold.
