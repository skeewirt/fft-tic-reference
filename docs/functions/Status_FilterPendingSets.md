# Status_FilterPendingSets

- **Address:** `0x1403052DC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned int Status_FilterPendingSets(int mode)`
- **Callers:** Battle_StatusResolve, Battle_StatusApply, Battle_ApplyActionResult, Formula_ElementAffinity, Formula_56_StatusOnlyApplication, MoveFind_ApplyTrap, BTurn_QueueTerrainPoison, Battle_TurnEngine, sub_140271AC0, sub_1403067D0, sub_1403095E4
- **Callees:** (none)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Filters the pending status add and remove sets of the acting unit (g_BattleActingUnit) in its result block (g_BattleActionBlock +29 add, +34 remove; five bytes each, the 40-bit status layout) and returns the sum of the ten set bytes (non-zero: something is left to add or remove).

## Behavior

- V: for a guest-flagged unit (unit +436 bit 7) the add set is first masked by g_StatusGuestMask.
- V: when the add set holds status 30 (byte 3 bit 0x02, Stop) and the unit already has it (+99 bit 0x02) and mode is 0, the add bit moves to the remove set.
- V: both sets are copied to the battle control record (+693675 / +693680) before filtering.
- V (mode 0): the add set loses every status the unit is immune to (innate_status_b, unit +0x5C) and every status it already has (bytes 0..2 from status_effective +0x61, bytes 3..4 from innate_status_a +0x57); with unit +5 bit 2 set, also those of a global record (I: party-wide masks).
- V: the remove set keeps only statuses the unit has as applied (unit +0x1EF) and never one of its innate statuses (+0x57): a status a job or item gives always stays.
- V (mode 0): a status s in the add set is dropped when the unit has any status of its blocked_by set (g_StatusPropertyTable row s +11, the address of row 0 byte 11 loaded at 0x140305420); then every status s still in the add set removes its cancels set (row +6, loaded at 0x14030547E) from the add set.
- V: returns the sum of the ten set bytes (byte values, not bits); a caller treats 0 as "the status does nothing" (e.g. a miss).
- V: the blocked_by test reads +0x61 as it stands at the call. A status the same result removes is still in it (Battle_StatusRefresh takes it out after this call and recomputes +0x61 as +0x57 | +0x1EF), so a result that removes KO and adds a status whose blocked_by holds KO (35 of the 40 statuses: all but 0, 1 Crystal, 14, 15 Chest and 23 Critical) loses the add: Battle_ApplyActionResult has already raised the HP, the unit gets up, the add is gone. The calls inside Battle_StatusApply's loop come after that refresh, so there the removed statuses no longer block.
- V: the game's own inflict records either add or remove (flag 0x10 of the record), never both, so no inflict record of the game revives and adds in one hit.

## Referenced by

- Called by: [BTurn_QueueTerrainPoison](BTurn_QueueTerrainPoison.md), [Battle_ApplyActionResult](Battle_ApplyActionResult.md), [Battle_StatusApply](Battle_StatusApply.md), [Battle_StatusResolve](Battle_StatusResolve.md), [Battle_TurnEngine](Battle_TurnEngine.md), [Formula_ElementAffinity](Formula_ElementAffinity.md), [MoveFind_ApplyTrap](MoveFind_ApplyTrap.md), [sub_140271AC0](sub_140271AC0.md), [sub_1403067D0](sub_1403067D0.md), [sub_1403095E4](sub_1403095E4.md), [sub_14030CAA8](sub_14030CAA8.md)
- Observed behaviours: [ReviveAndTraitorInOneHit](../behaviors/ReviveAndTraitorInOneHit.md), [StatusLoopsInflictCopyAndBattleTableLifetime](../behaviors/StatusLoopsInflictCopyAndBattleTableLifetime.md), [StatusPropertyRecordHasNoIconField](../behaviors/StatusPropertyRecordHasNoIconField.md), [StatusesAreFortyBitSetsInEightRegions](../behaviors/StatusesAreFortyBitSetsInEightRegions.md)

## Notes

Name is ours (formerly the sheet sub_1403052DC). The unit fields are reached through the result block with pointer arithmetic (block + 29 + k + (unit - block) + 58 = unit +0x57 + k), so +0x57, +0x5C and +0x1EF never appear as literal offsets. It is where the status sets of jobs and items take effect: immune (status_immune -> +0x5C) blocks adding, innate (status_permanent -> +0x57) blocks removing.

## Open questions

I: the global record OR-ed in for units with +5 bit 2 (party-wide status masks).
