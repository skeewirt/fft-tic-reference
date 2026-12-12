# Party_WriteBackAll

- **Address:** `0x140285A6C`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int64_t Party_WriteBackAll(void)`
- **Callers:** Inventory_RebuildOrders, Party_ReturnHandItems, Shop_Open, Party_SetSlotItem, sub_1402888E8, PartyUnit_SetAbilityWord, sub_1402BC258, sub_1402C314C, sub_1402D6E14, sub_140334208, sub_140367644, sub_1403690B0, sub_140369414
- **Callees:** PartyUnit_WriteBackToSave

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes every party unit's menu record back to its save record (PartyUnit_WriteBackToSave for each).

## Behavior

- V: loops 0 .. g_PartyUnitCount - 1 (the party count) and calls PartyUnit_WriteBackToSave for each.
- V: thirteen callers, among them the ability slot writer (PartyUnit_SetAbilityWord), Party_ReturnHandItems, Shop_Open and Inventory_RebuildOrders.
- V (2026-11-10 reading): the equip session's commit (sub_1402D6E14) calls it after sub_1402D65D4 has cleared the session marks, so the save records receive plain ids; Party_SetSlotItem and Party_ReturnHandItems call it with committed ids. It masks and tests nothing itself.

## State touched

- Calls: [PartyUnit_WriteBackToSave](PartyUnit_WriteBackToSave.md)

## Referenced by

- Called by: [EquipCard_ApplyCandidates](EquipCard_ApplyCandidates.md), [PartyUnit_SetAbilityWord](PartyUnit_SetAbilityWord.md), [Party_ReturnHandItems](Party_ReturnHandItems.md), [Party_SetSlotItem](Party_SetSlotItem.md), [Shop_Open](Shop_Open.md), [sub_1402888E8](sub_1402888E8.md), [sub_1402D6E14](sub_1402D6E14.md)
- Observed behaviours: [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md)

## Notes

Was sub_140285A6C (hand-written sheet replaced). Whole function read (43 bytes). Since PartyUnit_WriteBackToSave ends by building a unit work record from the save record (UnitWork_BuildFromSaveIndex) and copying the derived values back to the menu record, every call rebuilds every party unit's passive bits, stats and equipable classes.

## Open questions

None recorded.
