# BattleEventCond_Eval

- **Address:** `0x140239294`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int BattleEventCond_Eval(int op, int a2, int a3, int a4, int a5)`
- **Callers:** SceneTransition_CheckTables (the only caller)
- **Callees:** BattleEventCond_FindUnit, Battle_CheckOutcome, Unit_HasStatusGroup, Unit_FindByCharacter, SceneObject_FindBySlot, ScenePreview_IndexOfSlot, ScenePreview_FindEntry, ScenePreview_SlotOfIndex, Guide_TryAutoShow, EventChain_Find, sub_140257384, SceneVar_Read, SceneVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Evaluates one word of the battle trigger-condition list: the opcode and the next four words (sign-extended). Returns 1 = true (go on to the next word), 0 = false (stop this chain), 2 = fired (an event was started).

## Behavior

- V: op 1: SceneVar_Read(a2) == a3.
- V: ops 4..8: unit = BattleEventCond_FindUnit(a2) (-1 -> false). 4: true (the unit is present). 5: HP (+48) >= a3. 6: HP <= a3. 7: 100 x HP / (max HP (+50) + 1) >= a3. 8: the same <= a3.
- V: op 11 (0xB): the acting unit (g_PreviewUnitTable slot dword_1407DC494, 255 = none) has +401 == a2, or is the unit BattleEventCond_FindUnit(a2) with +401 in 120..124 and byte +0 == a2 (1..73).
- V: op 22 (0x16): Battle_CheckOutcome() == 0 (the battle is won by the stock rule: see that sheet).
- V: op 24 (0x18): the unit BattleEventCond_FindUnit(a2) stands on tile x a3 (+79), y a4 (+80), layer a5 (+81 >> 7).
- V: op 25 (0x19): SceneVar_Write(39, a2) (the event to run); during a Chronicle replay (dword_142E8A134 != 0) EventChain_Find(a2) is called as well and sub_140257384 run; returns 2.
- V: op 28 (0x1C): as op 25, plus GlobalWork +108 = 1.
- V: op 29 (0x1D): false as soon as a present unit (+1 != 0xFF, +494 & 0x10) with a non-zero +401 other than a2 is not in status group 0 (Unit_HasStatusGroup); else true.
- V: op 30 (0x1E): Guide_TryAutoShow(_, a2); returns 2.
- V: ops 31 / 32 (0x1F / 0x20): the situation flag byte n = a2 of g_UserSituation (+152 + n when +16 bit 0 is set, else +72 + n): 31 is true when it is set, 32 when it is clear.
- V: ops 33 / 34 (0x21 / 0x22): r = Unit_FindByCharacter(a2); 33: r >= 0 or r == -4; 34: r >= 0.
- V: op 35 (0x23): a ScenePreview entry with key a2 exists and has a slot below 21.
- V: op 37 (0x25): any scene object whose preview unit has +79 == a3, +80 == a4, +81 >> 7 == a5 and byte +4 == a2 (+4 is the colour row of the unit's look, from byte +0x17 of its entry; not its side: a treasure chest listed as a unit has one too).
- V: any other opcode (2, 3, 9, 10, 12..21, 23, 26, 27, 36, 38, 39 ...): false.

## State touched

- Calls: [BattleEventCond_FindUnit](BattleEventCond_FindUnit.md), [Battle_CheckOutcome](Battle_CheckOutcome.md), [Unit_HasStatusGroup](Unit_HasStatusGroup.md), [Unit_FindByCharacter](Unit_FindByCharacter.md), [SceneObject_FindBySlot](SceneObject_FindBySlot.md), [ScenePreview_IndexOfSlot](ScenePreview_IndexOfSlot.md), [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [ScenePreview_SlotOfIndex](ScenePreview_SlotOfIndex.md), [Guide_TryAutoShow](Guide_TryAutoShow.md), [EventChain_Find](EventChain_Find.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md)
- Reads: [g_PreviewUnitTable](../globals/g_PreviewUnitTable.md), [g_UserSituation](../globals/g_UserSituation.md)

## Referenced by

- Appears in flows: [BattleTriggerConditionsFromRowsToScan](../flows/BattleTriggerConditionsFromRowsToScan.md), [BattleTriggerConditionsFromRowsToScan](../flows/BattleTriggerConditionsFromRowsToScan.md), [WorldMapStoryEventFlow](../flows/WorldMapStoryEventFlow.md)
- Called by: [SceneTransition_CheckTables](SceneTransition_CheckTables.md)
- Observed behaviours: [EventConditionTablesAreByteCode](../behaviors/EventConditionTablesAreByteCode.md), [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)
- Resolves registries: [BattleTriggerConditionOpcodes](../registries/BattleTriggerConditionOpcodes.md)

## Notes

Reads SceneVar, g_PreviewUnitTable (0x141853CE0, 21 x 512), g_UserSituation and dword_1407DC494; writes scene variable 39 and GlobalWork +108. The words come from the EnhancedBattleEvent rows (see the behaviour EventConditionTablesAreByteCode).

## Open questions

? who acts on GlobalWork +108.
