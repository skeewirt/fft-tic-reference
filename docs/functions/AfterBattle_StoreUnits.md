# AfterBattle_StoreUnits

- **Address:** `0x1402C60E4`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int AfterBattle_StoreUnits(void)`
- **Callers:** `Battle_InitScene`
- **Callees:** `Item_CountOwnedAndEquipped`, `Item_GetRecord`, `ScenePreview_FindEntry`, `SceneVar_Read`, `SceneVar_Write`, `UnitWork_StoreToSaveSlot`, and 3 more

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

After a won battle, writes the battle's units back to the save records: party and guest units to their records (a unit that fell returns its equipment to the inventory and leaves), new guests to free guest records, and lists the units to offer on the join screen. Returns how many it listed.

## Behavior

- V: It walks the 54 party units and the five hand words of each one.
- V: A word equal to 255 is skipped as empty; anything else is tested against the 261 bound before use.
- V: For an accepted id it asks the owned-and-equipped counter whether the party already has 100 or more, and sells the excess through the record price when it does.
- V: Otherwise it increments the inventory count of that id by one.
- V: After each unit it writes 255 into a per-unit byte slot in a 600-byte-stride array and calls a helper that finishes the unit's equipment pass.
- V: It carries four separate 255 sentinel loads and one 255 byte store, because each pass over the slots re-establishes the empty value.
- V (2026-11-20): for each of the 54 roster records in use it searches battle records 0..20 (not only the placed range 16..20) for one whose +2 is the roster index, whose +0x1B5 is not 0xFF and whose +401 is not 0, and works on the pair (ScenePreview_FindEntry of +401); see the behaviour PartyResultsAreFoundBySaveIndexInAllRecords.
- I: The per-unit byte slot is some kind of equipment-changed or equipped-count marker, but the field it belongs to was not pinned.
- V: save records and battle units are paired by number alone: a battle unit whose record was emptied and filled again during the battle is stored over the new unit.
- V: a new guest is stored without a search for a save record of the same character; that search is made only for units offered on the join screen.
- V (2026-12-05): its return value is the number of entries it adds to the list at dword_14376CD40 (with dword_14376CC70 and dword_14376CBA0); Battle_InitScene ends at once when it is 0. Seen live: 0 after a won random battle.
- V (2026-12-13, the whole function read): first loop, over the save records in use: the battle record whose +2 is the record's index, present and with an event id, is that record's unit. When the unit is gone (+437 is 0x80 or 0xFF, or ScenePreview_FindEntry gives -3) and is not a leader (event id 1..3): unless bit 0 of +98 is set its seven equipment words go back to the inventory (an item already held 100 times is sold for gil, event variable 44), the record is freed (+1 = 0xFF) and Party_MarkCharacterGone(unit, 15) runs. Otherwise a leader (byte 1..3) is stored with UnitWork_StoreToSaveSlot(unit, 0); a unit with the guest bit (+6 & 1) or in a party record (+2 below 50) is stored with its guest bit; a unit of a guest record without the guest bit frees that record (+1 = 0xFF, unit +2 = 0xFF): the guest leaves.
- V: second loop, over battle records 0..20 with no save record (+2 = 0xFF), an event id other than 0 and 1..3, and a byte other than 1..3: only a unit with bit 0x10 of +6 (or bit 0x40 of +98) is kept. With the guest bit it is stored at once (UnitWork_StoreToSaveSlot(unit, 1), then SaveRecord_StampJoinOrder on the record). Without it, it is listed for the join screen (dword_14376CD40 its battle record, dword_14376CC70 a message key 5120 + 8 x byte + (event variable 33 & 7), dword_14376CBA0 its event id), its bits 0x01 and 0x08 cleared: a generic byte (0x80, 0x81) always; 0x82 only when the unit's +508 is 117 and a save record of byte 0x82 with +560 = 117 exists; any other byte only when no save record holds that byte.
- V (seen live 2026-12-13, Sand Rat's Sietch won): a guest with bits 0x01 and 0x10 and no save record went to guest record 52 (the first free of 50..53); +290 and +292 of the record were set after the store.
- V (seen live 2026-12-13, tested limit): an enemy-side entry given character byte 22 (OverrideEntryData sprite_shape), name key 22 (chara_name) and bit 0x10 was listed while no save record held byte 22; the join screen named it Mustadio, and Recruit stored a save record with byte 22, name key 22 and the entry's job (Archer), which the roster drew with that character's sprite.
- V (seen live 2026-12-13, Sand Rat's Sietch won): a party unit whose battle record +0x1B5 read 0x80 at the end of the battle was lost: a write watch saw its save record's +1 set to 0xFF at 0x1402C631F, and the unit was gone from the party. In the same pass an enemy-side unit with bit 0x10 and no guest bit was listed and offered on the join screen ('New Party Member', Recruit / Refuse), under its entry's name.
- V (2026-12-26): it takes a unit's event number (+401) and looks the record up again by it: of two units with the same number the first is worked on twice and the second not at all.
- V (2026-12-26): the units that offer to join are shown by a page of its own (0x1401442FC), which copies at most 50 numbers.

## State touched

- Calls: [Item_GetRecord](Item_GetRecord.md), [ScenePreview_FindEntry](ScenePreview_FindEntry.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md), [UnitWork_StoreToSaveSlot](UnitWork_StoreToSaveSlot.md)
- Reads: [g_PartyUnits](../globals/g_PartyUnits.md)
- Writes: [g_InventoryCounts](../globals/g_InventoryCounts.md), [g_UnitSaveData](../globals/g_UnitSaveData.md)

## Referenced by

- Called by: [Battle_InitScene](Battle_InitScene.md)
- Observed behaviours: [AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags](../behaviors/AfterBattleUnitsJoinOrStayAsGuestsByTheirFlags.md), [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md), [NameNumberReaders](../behaviors/NameNumberReaders.md), [PartyResultsAreFoundBySaveIndexInAllRecords](../behaviors/PartyResultsAreFoundBySaveIndexInAllRecords.md), [StockBattleEntriesCarryTheGuestAndOfferBits](../behaviors/StockBattleEntriesCarryTheGuestAndOfferBits.md), [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md), [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md), [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md)

## Notes

The name is ours (the database label was sub_1402C60E4); the item pass the first bullets describe is the gone-unit branch of the first loop.

- I: Read the equipment loop and the sale branch; the per-unit tail call was not identified.

## Open questions

- ?: What does the 600-byte-stride byte slot at the end of each unit pass hold?
