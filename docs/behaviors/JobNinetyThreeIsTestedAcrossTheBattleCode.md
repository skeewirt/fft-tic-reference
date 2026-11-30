# JobNinetyThreeIsTestedAcrossTheBattleCode

- **Kind:** observed behaviour
- **Scope:** engine (battle actions)
- **Area:** [Job data](../areas/job-data.md)
- **Affects:** [Formula_DrawOutGate](../functions/Formula_DrawOutGate.md), [Formula_99_SpeedTimesWeaponPower](../functions/Formula_99_SpeedTimesWeaponPower.md), [BattleAct_NoEffectStep](../functions/BattleAct_NoEffectStep.md), [BattleRange_MarkRing](../functions/BattleRange_MarkRing.md), [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Job id 93 (Mime in the stock Job text table) is not a value in one place: the battle code compares a record's byte +3 (a battle unit's job byte) with 93 at about a dozen instructions, in the action, range, reaction, MP, result and formula code.

## Behavior

- V (IDA census 2026-11-29, every compare of an operand with the constant 93 in .text): byte +3 of a record at Formula_DrawOutGate 0x140306569 (a Draw Out katana does not break), Formula_99_SpeedTimesWeaponPower 0x14030939B (a thrown weapon is not caught), BattleAct_NoEffectStep 0x1402068BA, BattleRange_MarkRing 0x14027FEF8, sub_1402828E4 0x1402829A6, sub_1402829FC 0x140282A00, BattleAction_BuildReaction 0x140282DD7, sub_14030B1A0 0x14030B24F, sub_14030B4F0 0x14030B78D, sub_14030D0E4 0x14030D0F3; byte +3 of the battle unit table (0x141853CE3 + slot x 512) at BattleAct_BuildResult 0x140281FCD and sub_14027F270 0x14027F2EB.
- V: job row 93 is named Mime in the stock Job text table.
- I: these are the rules of the job that repeats other units' actions; each site was not read one by one, so what each one exempts is known only for the two formulas above. Moving the rule to another job means a job flag read at every site, not one number.

## Open questions

? what each of the other ten sites does for job 93; ? the other 37 compares with 93 in .text (other offsets, registers, the runtime string code) were not checked as job tests.
