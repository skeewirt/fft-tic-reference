# Ai_ListUnitCommands

- **Address:** `0x140316D24`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Ai_ListUnitCommands(int slot, int command, int count)`
- **Callers:** sub_140316B04 (from Ai_BuildUnitProfile)
- **Callees:** Skillset_BuildAbilityList, AbilityAction_GetRecord, Item_GetRecord, Unit_IsSetAbilityLearned

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills a unit's AI command table row with the usable abilities of one of its command sets; returns the new entry count.

## Behavior

- V: arguments: the unit slot, the command (skillset) byte (the caller loads it from unit +0x12 or +0x13) and the number of entries already in the row. The row is byte_141873038[unit] x 34 entries of 4 bytes in g_AiCommandTable (AiCommandEntry).
- V: by command kind (g_CommandKind[command]): 2 adds up to six fixed entries (ids 122..124 when Unit_IsSetAbilityLearned(unit, command, 0) passes, 125..127 for 1) and one more when any of 12 further checks passes; 3 adds one entry (word = slot << 10); 10 returns at once when the item named by the row header's item word (header +4) has type byte 10; 9 adds one jump entry (byte +2 = 18, word = slot << 10) when no list ability below 0x18F was added; every kind loops the 16 slots of Skillset_BuildAbilityList(command, 1).
- V: ids of 0x170 and above go straight to the Unit_IsSetAbilityLearned(unit, command, slot) availability check.
- V: an ability is listed only when its aux record +7 is negative (flags4 bit 31, 0x140316F1D), its MP cost (AbilityAction record +13, halved by a unit flag) is affordable, and its weapon needs (record +6 bits 8 / 4) match the unit (+0x1B6).
- V: each entry word is id | slot << 10; bit 0x08 of the entry flags is set for the fourth list ability of a monster set (0xB0..0xDF).
- V: stale read: at 0x140316F6B it tests g_AiCurrentAction +14 & 4 (faith-based), but neither it nor its caller sub_140316B04 builds the current action, so the Atheist gate uses the action built last, not the ability being listed (behaviour AiStaleFaithGate).
- V: when the AI command row is built it leaves out an action whose MP cost (row +13 read at 0x140316F46, halved with unit +0x99 bit 7, an offset read through the unit pointer register; the other flagged literals are bit masks of the flags tests) is above the unit's MP; the row is built at battle load and when statuses change, not every turn.

## State touched

- Calls: [Skillset_BuildAbilityList](Skillset_BuildAbilityList.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [Item_GetRecord](Item_GetRecord.md), [Unit_IsSetAbilityLearned](Unit_IsSetAbilityLearned.md)
- Reads: [g_AiCurrentAction](../globals/g_AiCurrentAction.md), [g_CommandKind](../globals/g_CommandKind.md)
- Writes: [g_AiCommandTable](../globals/g_AiCommandTable.md)

## Referenced by

- Called by: [sub_140316B04](sub_140316B04.md)
- Observed behaviours: [AiCommandTableHolds34EntriesAUnit](../behaviors/AiCommandTableHolds34EntriesAUnit.md), [AiStaleFaithGate](../behaviors/AiStaleFaithGate.md), [BattleAbilityListsReadOnlySlots0To15](../behaviors/BattleAbilityListsReadOnlySlots0To15.md), [BattleCommandMenuCarriesSetsAsBytes](../behaviors/BattleCommandMenuCarriesSetsAsBytes.md), [HalfOfMpHalvesInSixPlaces](../behaviors/HalfOfMpHalvesInSixPlaces.md)

## Notes

Name is ours.

## Open questions

None recorded.
