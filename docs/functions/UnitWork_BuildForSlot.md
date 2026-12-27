# UnitWork_BuildForSlot

- **Address:** `0x140284F6C`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int UnitWork_BuildForSlot(int16_t slot, void *a2, int mode)`
- **Callers:** sub_1400DCDBC, sub_1400DCF18, sub_1400DCFE4, sub_1401004B4, sub_14021A030, sub_140246014, sub_1402B803C, Inventory_RebuildOrders, sub_1402BC720, sub_1402C314C, sub_1402CEEE8, sub_1402EEE30, sub_1402FB4F8, sub_1403264A0, sub_140326EF8, sub_140332DB0, sub_1403666CC, sub_14036AC74, sub_14036B71C
- **Callees:** EventVar_Read, memset, UnitWork_BuildFromSaveIndex, memmove, PartyUnit_FillFromWork, Job_IsHiddenFromTree, Item_CanUnitEquip, sub_140360780, sub_140285C30, sub_14041FAE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a unit work record for a party slot from the save record, then applies the job row and the equipment so the caller can read derived stats without touching the live unit.

## Behavior

- V: the first argument is a 16-bit slot and the second a kind; kinds 0x65 and 0x68 take a special path.
- V: it copies a 0x200-byte record into a stack buffer, clearing it when the slot is outside the party, and fills it from the unit save table at 0x1411A7D10 with a stride of 0x258 (the base is image base + 0x11A7D10, the stride an imul).
- V: PartyUnit_FillFromWork copies the party-side fields into the work buffer, and sub_140285C30 applies the job row to it.
- V: Item_CanUnitEquip is consulted for the equipment words, and Job_IsHiddenFromTree for the job visibility.
- V: the result is a complete work record: the job row stats, the equipment hands and the derived attack/evade values.
- V: the routine is called from the save, shop, job screen, errand and battle paths, so it is the shared way to materialise a unit.
- V: it returns no value; the caller supplies the buffer through the stack and reads it back.
- I: the special kinds 0x65 and 0x68 are the Mime and one other job whose row cannot be applied normally, because the kind is compared with the job ids before the copy.
- ?: whether the routine writes a live unit record or only the caller buffer; the body keeps the work record on the stack (answered below: it writes the party list).
- V (2026-12-13, corrects the bullets above): the third argument (r8) is a list mode, and the routine builds the party list. For every mode but 101 and 104 it walks the 54 save records, builds each one with UnitWork_BuildFromSaveIndex in a stack buffer and fills party record n of g_PartyUnitRecords (640 bytes each) with PartyUnit_FillFromWork; a unit the mode leaves out is overwritten by the next one, so the list holds only the accepted units. g_PartyUnitCount gets the count, which it returns; sub_140285C30 then builds the order list. Modes 101 and 104 copy a list sub_140360780 built.
- V: mode 10 accepts a unit that is not away (+359 = 0), has bit 0x04 of +112 clear and the word +62 = 0 (1 for a monster's command set, 176 to 223), whose job is not hidden from the tree, and whose character byte (+114) is 0x4A or more and not 162 / 163: it leaves out the story characters. Mode 11 takes the same units that can equip the item the first argument names; modes 100, 103 and 102 the units whose save index (+44) is below 50 (no guests); mode 0 every unit; a non-zero slot (first argument & 0x3FF) keeps only units holding that ability among +84..+93.
- V: the shop screens' mode comes from sub_1402BB37C: 12 for shop index 100, a list of 15 for 101 in four scenes, else 10 or 0 by the sign of the dword at +152 of the current screen's object; sub_1402BB31C turns it into 100, 103 or 101 in some states.
- V: modes 100 and 103 test the record's save index (+0x2C) against 50 at 0x1402851DC and leave the unit out when it is 50 or more; mode 102 makes the same test at 0x1402851C0.
- V (seen live 2026-12-13, Sand Rat's Sietch replayed): while the battle loads it is called in mode 100 twice, from Deployment_PrepareCandidates and once more after it; the deployment carousel lists the later list's units.
- V (seen live 2026-12-13): entering the Warriors' Guild, its Rename list and the Outfitter's Fitting list call it with mode 0; a direct call in mode 10 left out Ramza (byte 1) and the two guests in records 50 and 51 (bytes 4 and 7), and mode 0 listed every unit, the guests included.
- V (2026-12-27): ErrandUnitPick_Open sets g_SelectedShopIndex to 0, the case in which sub_1402BB37C asks for mode 10 (while the screen's dword at +152 is not negative).
- I: the errand unit picker's list is built in mode 10, and the bit 0x04 of +112 it refuses is the egg flag (save record byte +4).

## State touched

- Calls: [EventVar_Read](EventVar_Read.md), [UnitWork_BuildFromSaveIndex](UnitWork_BuildFromSaveIndex.md), [PartyUnit_FillFromWork](PartyUnit_FillFromWork.md), [Job_IsHiddenFromTree](Job_IsHiddenFromTree.md), [Item_CanUnitEquip](Item_CanUnitEquip.md)
- Reads: [g_UnitSaveData](../globals/g_UnitSaveData.md), [g_PartyUnits](../globals/g_PartyUnits.md), [g_JobTable](../globals/g_JobTable.md)

## Referenced by

- Called by: [Deployment_PrepareCandidates](Deployment_PrepareCandidates.md), [Guild_ScreenAction](Guild_ScreenAction.md), [Inventory_RebuildOrders](Inventory_RebuildOrders.md), [sub_140246014](sub_140246014.md), [sub_1402CEEE8](sub_1402CEEE8.md)
- Observed behaviours: [BattleRosterCopiesCarryTheBattleSlotAt44](../behaviors/BattleRosterCopiesCarryTheBattleSlotAt44.md), [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md), [MenusRememberTheUnitTheyWereFilledForInSignedBytes](../behaviors/MenusRememberTheUnitTheyWereFilledForInSignedBytes.md), [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md), [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md), [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md)

## Notes

Whole function read (941 bytes). The callers and the save-table stride are the ones the party/unit studies list.

## Open questions

None recorded.
