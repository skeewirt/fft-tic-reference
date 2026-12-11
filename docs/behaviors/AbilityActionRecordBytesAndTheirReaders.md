# AbilityActionRecordBytesAndTheirReaders

- **Kind:** observed behaviour
- **Scope:** engine (ability action table)
- **Area:** [Ability data](../areas/ability-data.md)
- **Affects:** [AbilityActionWorking](../tables/AbilityActionWorking.md), [AbilityActionRecords](../tables/AbilityActionRecords.md), [AbilityAction_GetRecord](../functions/AbilityAction_GetRecord.md), [BattleRange_MarkArea](../functions/BattleRange_MarkArea.md), [Ability_GetAuxRecord](../functions/Ability_GetAuxRecord.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md), [Action_BuildCurrentAction](../functions/Action_BuildCurrentAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which bytes of the 20-byte ability action record the game's code reads, and where: bytes +0 to +13 are read, +10 only through the current-action copy, and +14 to +19 are read by nothing.

## Behavior

- V: AbilityAction_GetRecord returns working copy + 20 x id with a bound of 368 rows; the working copy is made once from the built-in table (0x1CC0 bytes) and the table of overrides is applied on top of it.
- V: the 33 callers of AbilityAction_GetRecord read +1 (the area radius) at 0x140280BAD, +2 (the vertical tolerance) at 0x140280BB5, +3 and +4 (the first flag bytes) at 0x140280BA8 and 0x140280BA1, +5 at 0x140281806, +7 (the element) at 0x140206305, +8 (the formula) at 0x14020CAF2, +9 at 0x14028232E; +10 and the rest of the record are read through the 20-byte current-action copy at 0x1407B0794 written by Battle_ResolveAction and Action_BuildCurrentAction (63 reads fall inside the copy; the X parameter at +9 is 0x1407B079D, the Y parameter at +10 is 0x1407B079E).
- V: Ability_GetAuxRecord hands the same row out through its third pointer for ids below 0x170; its 18 callers read only +0, +3, +4, +5, +8, +12 and +13 of it (a +15 write in two of them is on another object that reuses the variable).
- V: bytes +14 and +15 and bytes +16 to +19 are read by no function; the only things that touch them are the block copies and one dword clear of the current-action block.
- V: BattleRange_MarkArea decodes +1 to +4 and +6 (see its sheet): radius (0xFF = the whole map), vertical tolerance, the fixed-area bit of +3, the centre selection and the direction passes of +4 and the absolute-area bit of +6.
- V: the kind rows of the passive and special abilities have their own readers: kind 4 (charge rows) byte +0 is the charge time, handed to TurnList_FindChargeLanding; its byte +1 has no reader in any of the readers of the table.

## Notes

Detail and evidence: the sheets AbilityAction_GetRecord, BattleRange_MarkArea, Ability_GetAuxRecord and BattleAct_SetupEffect.

## Open questions

? whether the charge rows' byte +1 is a power read through a table of formulas; ? the use of the 15 stock rows with area radius 0xFF.
