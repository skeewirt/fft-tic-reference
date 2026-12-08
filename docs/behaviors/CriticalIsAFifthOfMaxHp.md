# CriticalIsAFifthOfMaxHp

- **Kind:** observed behaviour
- **Scope:** engine (status 23, Critical)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_1403067D0](../functions/sub_1403067D0.md), [Battle_ApplyActionResult](../functions/Battle_ApplyActionResult.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A unit is in Critical while its HP is at most max HP / 5. Three routines test it, each with its own copy of the division (a multiply by 0xCCCCCCCD, then a shift right by 2).

## Behavior

- V: sub_1403067D0 (called from Battle_ResolveAction) compares r8d with max HP / 5 (0x140306909) and, when r8d is at most that and the unit's +0x9A is not negative, sets bit 0x40 of +0x1E of the block in rbx. I: r8d is the HP the action leaves (the block's heal + HP - the damage after Battle_ScaleByDifficulty).
- V: Unit_ReloadFromJobRow (0x140278856) sets or clears bit 0 of the unit's +0x1F1 from the same test on the unit's own HP.
- V: Battle_ApplyActionResult (0x14030A917) puts Critical in the add list (+0x1F) or the remove list (+0x24) of the result after a hit.
- V (tested live 2026-12-07, all three limits raised to max HP in memory): every unit at full HP went into Critical.

## Open questions

None recorded.
