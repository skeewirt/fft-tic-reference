# ShortChargeHalvesTheChargeTime

- **Kind:** observed behaviour
- **Scope:** engine (supports Short Charge +0x9B bit 0x08, Non-charge bit 0x04)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_140281488](../functions/sub_140281488.md), [Unit_ListLearnedSetAbilities](../functions/Unit_ListLearnedSetAbilities.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Short Charge halves an action's charge time, rounded up; Non-charge makes it 0. The action builder keeps the time in the unit's +0x18D; the command lists compute the same for display.

## Behavior

- V: the charge time is the action record's +0x0C & 0x7F; an action with record +5 bit 0x04 is left as it is.
- V: sub_140281488 (called from BattleAction_ApplyRequest) reads the unit's +0x9B (forced to 4 when dword_14185670C is set and dword_1418566FC & 0x1A): bit 0x08 gives (time + 1) >> 1 (0x140281835), bit 0x04 gives 0; with its third argument set it stores the time in +0x18D.
- V: Unit_ListLearnedSetAbilities (the command lists) does the same with r12 = 1 for Short Charge ((time + 1) >> 1 at 0x14030E53F) and 2 for Non-charge.
- V (tested live 2026-12-07, the Short Charge step forced to 0 in memory, Ramza with the bit set): Cure resolved at once, with no turn of waiting (HP 44 -> 71).

## Open questions

None recorded.
