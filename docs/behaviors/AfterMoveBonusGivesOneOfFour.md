# AfterMoveBonusGivesOneOfFour

- **Kind:** observed behaviour
- **Scope:** engine (battle, after a move)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Unit_ApplyAfterMoveBonus](../functions/Unit_ApplyAfterMoveBonus.md), [Unit_RollAccrueAmount](../functions/Unit_RollAccrueAmount.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

After a move, a unit gets at most one of the four after-move bonuses (Lifefont, Manafont, Accrue EXP, Accrue JP), the first in that order whose movement bit is set; the amounts are a tenth of max HP or MP, or a roll of 1 to the unit's Move (at most 99), doubled by EXP Boost or JP Boost.

## Behavior

- V: Unit_ApplyAfterMoveBonus tests +0x9C 0x01 (493), +0x9D 0x80 (494), +0x9D 0x40 (495), +0x9D 0x20 (496) as an else-if chain and writes one result: HP heal (max HP + 9) / 10, MP heal (max MP + 9) / 10, EXP (result +42) or JP (result +43).
- V: Unit_RollAccrueAmount: 1 + ((r & 0x7FFF) * Move) >> 15 from the battle's xorshift state, capped at 99 (or a forced byte when byte_1437414B0 is not 0xFE).
- V: EXP is doubled when +0x99 bit 0x20 (464) is set; JP when +0x99 bit 0x40 (463) is set, else when +0x1F8 bit 0x800 is set.

## Open questions

? the status group (4) that blocks every bonus.
