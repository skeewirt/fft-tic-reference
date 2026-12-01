# OnHitReactionsAreChosenBeforeTheHitTest

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle formulas](../areas/formulas.md)
- **Affects:** [Battle_ApplyActionResult](../functions/Battle_ApplyActionResult.md), [Reaction_PickOnHit](../functions/Reaction_PickOnHit.md), [Reaction_RollOnFormulaValue](../functions/Reaction_RollOnFormulaValue.md), [BattleAction_ReleaseCharged](../functions/BattleAction_ReleaseCharged.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Battle_ApplyActionResult chooses the on-hit reaction (Counter and the others of Reaction_PickOnHit) before it tests the result's hit byte, so a target an action missed can still have a reaction chosen (seen live: Counter answered a miss); the reaction is started later from the target's pending reaction word, with no hit test.

## Behavior

- V (code read): Battle_ApplyActionResult calls Reaction_PickOnHit, then returns at once when the result block's byte 0 (hit) is 0; the HP-damage and critical reactions (Reaction_RollOnHpDamage, Reaction_RollAtCritical) and the result reactions come after that test.
- V (code read): Reaction_RollOnFormulaValue needs only the action's own flag byte (record +6, at 0x1407B079A; bit 0x10 for Counter) and the Brave roll; it writes the reaction id to the result block's word +0x10.
- V (code read): BattleAction_ReleaseCharged starts the reaction of any unit whose word +0x1CE (that result word) is set; it does not read the hit byte.
- V (code read): BattleAct_NoEffectStep calls Battle_ApplyActionResult for every target of the action, missed ones included.
- V (seen live 2026-11-30, a random battle at Zeklaus Desert): a unit with Counter, Brave 100 and class evasion 100 (+0x4B), attacked from the front with a preview of 0 % hit: the attack missed (its HP stayed 45) and the counter followed (the attacker's HP went 37 -> 15, written by Battle_ApplyActionResult).

## Open questions

None recorded.
