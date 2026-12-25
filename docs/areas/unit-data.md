# Unit data

Unit save, work and party records, stat and growth computation, egg hatching and scripted battle entries.

Functions: 100, Structures: 5, Globals: 9, Registries: 4, Observed behaviours: 23, Tables: 1.

## Functions (100)

| Name | Address | Purpose |
|---|---|---|
| [AfterBattle_StoreUnits](../functions/AfterBattle_StoreUnits.md) | `0x1402C60E4` | After a won battle, writes the battle's units back to the save records: party and guest units to their records (a unit that fell returns its equipment to the inventory and leaves), new guests to free guest records... |
| [Battle_BuildEntryUnits](../functions/Battle_BuildEntryUnits.md) | `0x14030428C` | Builds the battle units of the current battle from its 16 entries: fetches the entry block, lets the battle's OverrideEntryData rows overwrite the entries, then places the units. |
| [Battle_FindRecordByPartyIndex](../functions/Battle_FindRecordByPartyIndex.md) | `0x1403033CC` | Finds the battle record of a party record. |
| [Battle_GetEntryBlock](../functions/Battle_GetEntryBlock.md) | `0x14028416C` | The 16 spawn entries (40 bytes each, 640 bytes) of the current battle inside the loaded entry data. |
| [Battle_PlaceEntryUnits](../functions/Battle_PlaceEntryUnits.md) | `0x14027128C` | Builds battle unit i (g_PreviewUnitTable + 512 x i) from entry i for the 16 entries of a battle, decides who is placed and queues each placed unit's look. |
| [Calendar_ZodiacIndexFromDayOfYear](../functions/Calendar_ZodiacIndexFromDayOfYear.md) | `0x140279328` | Returns the zodiac sign index (0..11) of a day of the year by counting how many of twelve start-day thresholds the day has reached. |
| [CharaColorSkin_Resolve](../functions/CharaColorSkin_Resolve.md) | `0x1401E39BC` | Resolves a CharCLUT chara_color_skin value to the skin to use. |
| [CharaName_GetDisplayName](../functions/CharaName_GetDisplayName.md) | `0x1401E8B7C` | Returns the display name of a name key: the CharaName table's name, or the unit's own stored name string when the row says so. |
| [CharClut_GetColorSkin](../functions/CharClut_GetColorSkin.md) | `0x1401E3A10` | Reads the chara_color_skin column (+0x10) of the CharCLUT row (key, 0) and resolves it. |
| [EquipAbilityList_Build](../functions/EquipAbilityList_Build.md) | `0x140367D24` | Builds the list a row of the Equip & Abilities panel opens (second command, reaction, support or movement abilities) for the selected party unit and hands each entry to the screen's list. |
| [EquipAbilityList_FillEntry](../functions/EquipAbilityList_FillEntry.md) | `0x140367AA0` | Fills one 180-byte list row from a 4-word ability list entry: the ability's name and icon, its job, its JP cost, and the equipped / blocked / not-learnable marks. |
| [GameState_ResetParty](../functions/GameState_ResetParty.md) | `0x140284500` | Resets the party-wide item state for a new game or a partial reset: the roster markers, the inventory counts, the Poachers' Den stock, the item badge block and the poach arrays, then the starting inventory and gil. |
| [Guild_MakeCandidates](../functions/Guild_MakeCandidates.md) | `0x1402EFBE0` | Makes the Warriors' Guild's 15 recruit candidates: save-shaped records of 564 bytes at 0x1408E6CB0, each a new level-1 generic unit, about half of them men and half women. |
| [Guild_RemoveHired](../functions/Guild_RemoveHired.md) | `0x1402EFD00` | After a hire: takes the hired candidate out of the Warriors' Guild's list (it moves to the end with no save record) and gives the others the next free save record and the next join order. |
| [Guild_ScreenAction](../functions/Guild_ScreenAction.md) | `0x1402EEE30` | The Warriors' Guild screen's action handler: it moves the screen between its pages (the Recruit list, a candidate's page, the fee, the hire) and answers the footer actions, among them 'Listen to Voice'. |
| [Hands_IsTwoHandGrip](../functions/Hands_IsTwoHandGrip.md) | `0x140284998` | Tells whether a pair of hand words holds one weapon gripped with both hands: a two-handed weapon, or with the Doublehand flag a weapon that may be held in both hands. |
| [Item_CanUnitEquip](../functions/Item_CanUnitEquip.md) | `0x1402886D0` | Answers whether a unit's job may equip an item, combining the job's equip-category bits with a small set of item ids the game special-cases. |
| [Item_CanUnitEquipPreview](../functions/Item_CanUnitEquipPreview.md) | `0x140396F1C` | The preview-record twin of the equip check: it decides whether the job shown in an equip preview could equip the candidate item. |
| [JobScreen_RefreshAfterChange](../functions/JobScreen_RefreshAfterChange.md) | `0x1402BD05C` | Refreshes the job/equip screen after a change: it copies the selected party record into the 0x1407B27xx record, the 0x141876E90 panel block and the 0x141876C80 tail record, then rebuilds the job list. |
| [OverrideEntry_FillUnitEntry](../functions/OverrideEntry_FillUnitEntry.md) | `0x1401EA638` | Copies one OverrideEntryData row into a 40-byte unit entry of a scripted battle: the fields whose row value is not the 'keep' marker overwrite the entry, and the flag bytes build a bit set. |
| [OverrideEntry_LoadBattleEntries](../functions/OverrideEntry_LoadBattleEntries.md) | `0x1401EA574` | Fetches the 16 pre-placed unit entries of one scripted battle from OverrideEntryData (nxd table 96) and converts each row into a 40-byte unit entry. |
| [Party_EggUpkeep](../functions/Party_EggUpkeep.md) | `0x140289900` | Per-step upkeep of monster eggs over the 54 save slots: counts down existing eggs and hatches them, and may also create a new egg from a monster that carries an Egg key. |
| [Party_GetSlotState](../functions/Party_GetSlotState.md) | `0x140289298` | Returns the availability state of one party slot: usable, absent, blocked or a special job, as a small signed code. |
| [Party_GetSlotStateSpecial](../functions/Party_GetSlotStateSpecial.md) | `0x140289320` | Wrapper around the party slot check that replaces the usable result with the special-job code for jobs 161 and 164. |
| [Party_JoinFlaggedUnits](../functions/Party_JoinFlaggedUnits.md) | `0x140227458` | Stores in the party, at once, every battle unit that is marked to join and is not yet in it (event instruction 0x43 with 1). |
| [Party_MarkCharacterGone](../functions/Party_MarkCharacterGone.md) | `0x1402C5178` | Sets the state variable of the character a unit is (Party_WriteCharacterStateVar) to the given value when the unit leaves; for the two bytes 15 and 72 only when no other save record still holds either. |
| [Party_ReturnHandItems](../functions/Party_ReturnHandItems.md) | `0x140288A24` | Returns a party unit's equipment to the inventory and clears its slots, with special handling for the two-handed and dual-wield cases. |
| [Party_SetSlotItem](../functions/Party_SetSlotItem.md) | `0x140288590` | Puts an item into one of a party unit's five equipment words (0 takes the item off): the old item goes back to the inventory, the hands are kept in the game's order. |
| [Party_WriteBackAll](../functions/Party_WriteBackAll.md) | `0x140285A6C` | Writes every party unit's menu record back to its save record (PartyUnit_WriteBackToSave for each). |
| [Party_WriteCharacterStateVar](../functions/Party_WriteCharacterStateVar.md) | `0x1402C50E4` | Writes a story character's state variable: the scene variable the game keeps for that character, found from its character byte. |
| [PartyMenu_EquipAbilityWord](../functions/PartyMenu_EquipAbilityWord.md) | `0x140333338` | Equips one ability list word into an ability slot of the selected party unit (the Equip & Abilities lists and the combat sets): it checks the word's list flags, then stores the plain id through PartyUnit_SetAbilityWord. |
| [PartyUnit_BuildPreviewStats](../functions/PartyUnit_BuildPreviewStats.md) | `0x140286FEC` | Fills two small stat blocks with what a party unit would have after a job, equipment or ability change, through UnitWork_BuildPreview and PartyUnit_FillFromWork. |
| [PartyUnit_CopyToScratch](../functions/PartyUnit_CopyToScratch.md) | `0x140289894` | Copies party record `index` (g_PartyUnits[index], 640 bytes) whole into the scratch party record that g_PartyUnitScratch points at. |
| [PartyUnit_FaceIndexForJob](../functions/PartyUnit_FaceIndexForJob.md) | `0x1402897B4` | Maps a job id to the face (portrait) record index of a generic unit. |
| [PartyUnit_FillFromWork](../functions/PartyUnit_FillFromWork.md) | `0x140284A08` | Builds the 640-byte party record B from a work record C and the save record A. B is the record the status and job screens read, including the job unlock mask they test. |
| [PartyUnit_FillFromWorkRecord](../functions/PartyUnit_FillFromWorkRecord.md) | `0x140360048` | Builds a party record B from a work record C alone (the per-job arrays come from C). |
| [PartyUnit_GetFaceRecord](../functions/PartyUnit_GetFaceRecord.md) | `0x140289548` | Selects the face / portrait record of a party unit and writes it to the output: 12 bytes copied from `g_PartyFaceRecords` plus a rebuilt face-variant word. |
| [PartyUnit_ReloadEquipment](../functions/PartyUnit_ReloadEquipment.md) | `0x1402BD924` | Rebuilds the selected unit's work record from its save row and refreshes the three screen records: the 0x1407B27xx party record, the 0x141876E90 panel block and the per-unit stat block. |
| [PartyUnit_SetAbilityWord](../functions/PartyUnit_SetAbilityWord.md) | `0x14028916C` | Stores one word in a party unit's ability slots (job command, second command, reaction, support, movement), writes every party unit back to its save record and, when asked, picks the unit's gear again. |
| [PartyUnit_WriteBackToSave](../functions/PartyUnit_WriteBackToSave.md) | `0x140285744` | Writes one party unit's record back into its 600-byte save row. |
| [Recruit_GenerateUnit](../functions/Recruit_GenerateUnit.md) | `0x140275310` | Fills a fresh save record with a newly generated unit: identity marker, starting job, birth sign, Brave and Faith, stat accumulators, equipment and sprite palette. |
| [SaveRecord_FindEmpty](../functions/SaveRecord_FindEmpty.md) | `0x1402751D0` | Finds an empty save record. |
| [SaveRecord_FindEmptyMember](../functions/SaveRecord_FindEmptyMember.md) | `0x140275254` | Finds an empty save record of the members. |
| [SaveRecord_RenumberJoinOrder](../functions/SaveRecord_RenumberJoinOrder.md) | `0x140279470` | Renumbers the join-order byte +292 of every live save record 0, 1, 2 ... in the order of the values they hold, closing the gaps a unit that left made. |
| [SaveRecord_StampJoinOrder](../functions/SaveRecord_StampJoinOrder.md) | `0x140279508` | Gives a save record that a unit just joined its two order numbers (one past the highest each live record holds) and clears its trailing 3 x 88-byte block. |
| [sub_1400DC4C8](../functions/sub_1400DC4C8.md) | `0x1400DC4C8` | A test on a finished action's achievement notification (kind 9, BattleActionEndNotification): it decides whether the acting unit and its target list qualify, and counts the targets the caller's callback accepts. |
| [sub_1400DDC70](../functions/sub_1400DDC70.md) | `0x1400DDC70` | The complement of the Mime predicate: it accepts a battle unit that is not a Mime and carries a particular marker, then walks the target list looking for an entry that is flagged. |
| [sub_1400FA7AC](../functions/sub_1400FA7AC.md) | `0x1400FA7AC` | Adds an equipped item's attribute record and added-effect statuses to a unit's status state. |
| [sub_1401ACAA4](../functions/sub_1401ACAA4.md) | `0x1401ACAA4` | Sets a new state of the Warriors' Guild screen: hands it to each of its pages and sets the footer guide text and the input mode for it. |
| [sub_1401ACD94](../functions/sub_1401ACD94.md) | `0x1401ACD94` | The Warriors' Guild screen's input step for one state: reads the page's result and sets the next state in *next. |
| [sub_1401EA910](../functions/sub_1401EA910.md) | `0x1401EA910` | Adds an OverrideEntryData row's HP and Speed growth bonuses to a unit work record, by the play mode (the configuration byte +196). |
| [sub_1402760E8](../functions/sub_1402760E8.md) | `0x1402760E8` | The end of a unit build: loads the unit's equipment, applies the equipment attributes and the move and jump bonuses, then sets the name key. |
| [sub_140287118](../functions/sub_140287118.md) | `0x140287118` | The stat calculator behind `sub_140287354`: it masks the five unit and candidate words and computes the attack/defence differences into the block. |
| [sub_14028728C](../functions/sub_14028728C.md) | `0x14028728C` | Computes the equip block's stat deltas from the unit's live words and the candidate array, comparing each pair masked to ten bits. |
| [sub_140287354](../functions/sub_140287354.md) | `0x140287354` | Clears the equip block and recomputes it from the record, the unit words and the candidate words through `sub_140287118`. |
| [sub_140287398](../functions/sub_140287398.md) | `0x140287398` | Sums the stat contributions of five equipment words into the 0x141876E90 block (or a caller block) using only their masked ids. |
| [sub_140288788](../functions/sub_140288788.md) | `0x140288788` | Validates whether a unit can equip an id in a slot and whether the other hand's weapon conflicts with it; returns 1 for a legal pick, 0 for a legal-but-not-needed pick, and a negative value for a refusal. |
| [sub_1402888E8](../functions/sub_1402888E8.md) | `0x1402888E8` | Sets a party unit's job, returns the old equipment to the inventory and, when asked, equips the best available set for the new job. |
| [sub_1402D5B6C](../functions/sub_1402D5B6C.md) | `0x1402D5B6C` | The Outfitter cancel/restore: for every party unit and every one of its five equipment words, it puts the override word back when the live word is flagged or when an override exists, then clears the override. |
| [sub_1402D6464](../functions/sub_1402D6464.md) | `0x1402D6464` | Clears one party equipment slot and either refunds a pending purchase or preserves the original word in the per-unit override array. |
| [sub_1402D64CC](../functions/sub_1402D64CC.md) | `0x1402D64CC` | Puts the override word back into a cleared slot, or clears the slot's override when the slot is not restored. |
| [sub_1402D65D4](../functions/sub_1402D65D4.md) | `0x1402D65D4` | The Outfitter commit strip: it removes the session bits from every party equipment word, returns each stored original to the inventory, and clears the override array. |
| [sub_1402D7280](../functions/sub_1402D7280.md) | `0x1402D7280` | Applies one shop/Outfitter pick to a party unit slot: it refuses a "cannot equip" candidate, removes the old slot, records the new price, and writes the chosen item id with the session-pending bit 15. |
| [sub_1402D7584](../functions/sub_1402D7584.md) | `0x1402D7584` | Copies the selected unit's equipment words to a caller buffer and substitutes the override word for any word that is session-pending (or, with the third argument, empty). |
| [sub_140316C90](../functions/sub_140316C90.md) | `0x140316C90` | A thin weapon-record lookup for a unit: it filters the empty and out-of-range ids and returns the weapon sub-record. |
| [sub_1403331F8](../functions/sub_1403331F8.md) | `0x1403331F8` | Changes one equipment slot of the unit shown in the status panel, including the two-hand and shield-slot cases, and refreshes the panel afterwards. |
| [sub_14034DE90](../functions/sub_14034DE90.md) | `0x14034DE90` | Equipment refresh for the scene and battle unit records: it rewrites the per-slot item-id word at unit +0x1C2 from the party records. |
| [sub_140396984](../functions/sub_140396984.md) | `0x140396984` | Fills the attribute part of an equip preview: which stats an item would add and which of them the unit already has. |
| [sub_140396D08](../functions/sub_140396D08.md) | `0x140396D08` | Validates an equip preview against the unit's current equipment: it compares the candidate item with the item already in the slot and with the job's equip rules. |
| [Unit_ApplyEquipAbilities](../functions/Unit_ApplyEquipAbilities.md) | `0x14027788C` | Adds the item classes that the unit's equip support abilities allow to its equipable-class mask, from one byte of fixed bits. |
| [Unit_ApplyEquipment](../functions/Unit_ApplyEquipment.md) | `0x1402779EC` | Adds the armor and attribute contributions of a unit's equipped items to the unit's stats. |
| [Unit_ApplyLevelGrowth](../functions/Unit_ApplyLevelGrowth.md) | `0x140278B24` | Raises a save record's level by a number of levels, growing the five 24-bit stat accumulators at each step from the job row's growth C values. |
| [Unit_ApplyMoveJumpBonuses](../functions/Unit_ApplyMoveJumpBonuses.md) | `0x140277C58` | Adds the Move and Jump bonuses of the unit's movement ability bits to Move (+0x42) and Jump (+0x43) and caps them; with keepHpMp 0 it first fills HP and MP to their max. |
| [Unit_ApplySpawnRecord](../functions/Unit_ApplySpawnRecord.md) | `0x14027612C` | Applies a 40-byte spawn entry to a unit work record before the job and stat build: copies the side and presence byte, picks the save-record path for party and guest units, and sets level, birthday, Brave and Faith... |
| [Unit_BuildAbilityBits](../functions/Unit_BuildAbilityBits.md) | `0x140276DF4` | Rebuilds a battle unit's passive-ability bit map from its innate ability words and its equipped reaction, support and movement ability. |
| [Unit_BuildFromRecord](../functions/Unit_BuildFromRecord.md) | `0x140275CA4` | Builds a unit work record from a spawn record: applies the record, sets up job state, abilities and growth, computes the stats and the starting equipment. |
| [Unit_BuildRsmAbilityList](../functions/Unit_BuildRsmAbilityList.md) | `0x140278358` | Answers a reaction / support / movement request of a spawn record: a fixed id is returned as is, a 'random' request (>= 0x1FE) picks one of the learned RSM abilities of the unit. |
| [Unit_ComputeStats](../functions/Unit_ComputeStats.md) | `0x140276EBC` | Turns a work record's five 24-bit stat accumulators and the job row's growth pairs into the unit's displayed HP, MP, Speed, PA and MA. Called whenever a work record is built or refreshed. |
| [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md) | `0x140272538` | Finds a unit by its character number (byte +0 of a unit record) among the battle units, then the absent ones, then the save records, and tells where it is by the return value. |
| [Unit_GetFaceIndex](../functions/Unit_GetFaceIndex.md) | `0x1402896B8` | Maps a unit job and its variant byte to the face index the portrait and unit panel draw. |
| [Unit_InitAbilitiesFromJob](../functions/Unit_InitAbilitiesFromJob.md) | `0x1402771C8` | Gives a unit built from a spawn record its first command, the abilities it has learned in the generic jobs, its innate abilities and its reaction, support and movement. |
| [Unit_InitJobJp](../functions/Unit_InitJobJp.md) | `0x1402770BC` | A new unit's starting JP in one job: the GeneralJob curve's value at the job's level plus a random part. |
| [Unit_LoadEquipmentAndEvade](../functions/Unit_LoadEquipmentAndEvade.md) | `0x1402778D4` | Fills the unit work record's weapon and evade bytes (+68..+78) from the job row and the equipped items. |
| [Unit_QueueJobAbilitiesToLearn](../functions/Unit_QueueJobAbilitiesToLearn.md) | `0x1402781A8` | Marks the abilities of one job as learned in a work record when they appear in a given list (unit setup). |
| [Unit_ReloadFromJobRowEx](../functions/Unit_ReloadFromJobRowEx.md) | `0x1402788EC` | The same re-read of the job row as Unit_BuildInnateStatuses (0x140278688, the plain variant), reading the status bytes from a second copy at +495 (head read). |
| [Unit_RollStartingStats](../functions/Unit_RollStartingStats.md) | `0x1402757B0` | Rolls the five 24-bit stat accumulators (HP, MP, Speed, PA, MA) of a new unit from a base value and a random span taken from the start row; the job is not an input. |
| [Unit_SetAbilityBit](../functions/Unit_SetAbilityBit.md) | `0x140276E5C` | Records one passive ability (a reaction, support or movement ability) in the battle unit's passive-ability bit map; a reaction-range id also becomes the unit's equipped reaction. |
| [Unit_TryLearnAbility](../functions/Unit_TryLearnAbility.md) | `0x1402780B0` | Attempts to mark one ability of a job as learned in a work record, optionally charging JP and rolling the ability's learn chance. |
| [UnitEquipPanel_FillSlot](../functions/UnitEquipPanel_FillSlot.md) | `0x14029643C` | Fills one row of the Equip & Abilities panel: an equipment row (kind 0) with its item cell, or an ability row (kind 1) with the name and icon of the ability or command its slot holds. |
| [UnitWork_ApplyJobRow](../functions/UnitWork_ApplyJobRow.md) | `0x140276C64` | Copies a unit's JobTable row into its work record: skillset, innate abilities, equipment flags, growth pairs, Move/Jump, status groups, elemental groups and the three trailing bytes. |
| [UnitWork_ApplyStartingEquipment](../functions/UnitWork_ApplyStartingEquipment.md) | `0x140277564` | Gives a unit work record its starting equipment while the unit is built from a spawn entry: the entry's five slot bytes are taken as they are, or (0xFE) chosen by the game's level picker under the hand rules... |
| [UnitWork_BuildForSlot](../functions/UnitWork_BuildForSlot.md) | `0x140284F6C` | Builds a unit work record for a party slot from the save record, then applies the job row and the equipment so the caller can read derived stats without touching the live unit. |
| [UnitWork_BuildFromGuestOrPartyRecord](../functions/UnitWork_BuildFromGuestOrPartyRecord.md) | `0x1402766C8` | Finds the save record a spawn entry names and builds the work record from it. |
| [UnitWork_BuildFromSave](../functions/UnitWork_BuildFromSave.md) | `0x140275B84` | Builds the 512-byte unit work record C from a save unit record A. It first refreshes the unit's unlock mask inside the save record, then copies and completes the work record. |
| [UnitWork_BuildPreview](../functions/UnitWork_BuildPreview.md) | `0x140275EF4` | Builds a 512-byte unit work record from a party save record with a different job, equipment or ability words put in first: the what-if build the menus use to preview a change. |
| [UnitWork_CopySaveFields](../functions/UnitWork_CopySaveFields.md) | `0x140276758` | Copies the fields of a save unit record A into the work record C. It defines the A -> C offset mapping. |
| [UnitWork_InitFromSpawnRecord](../functions/UnitWork_InitFromSpawnRecord.md) | `0x14027699C` | Builds a new unit's job state in its work record from a spawn record: job levels, unlock mask, job row and secondary skillset. |
| [UnitWork_PickStartingItem](../functions/UnitWork_PickStartingItem.md) | `0x140277F10` | Chooses one item id for a starting-equipment slot: it scans one item kind's id range, keeps the ids the unit may use at its level (the strongest it meets first, and what follows it at or below that level), and... |
| [UnitWork_SetNameKey](../functions/UnitWork_SetNameKey.md) | `0x140277CF0` | Sets a unit's name key (work dword +508) and name string (work +332). |
| [UnitWork_StoreToSaveSlot](../functions/UnitWork_StoreToSaveSlot.md) | `0x140274EB8` | Writes a work record back into a save record: the unit's slot (a new slot for a recruit), job, flags, equipment and the per-job arrays. |

## Structures (5)

| Name | Size (bytes) | Summary |
|---|---|---|
| [BattleSpawnEntry](../structs/BattleSpawnEntry.md) | 40 | One 40-byte entry of a scripted battle's entry block: the description of one unit to build. |
| [PartyUnitRecord](../structs/PartyUnitRecord.md) | 640 | A unit as the party, status and job screens read it (55 records at g_PartyUnitRecords, reached through g_PartyUnits). |
| [UnitSaveRecord](../structs/UnitSaveRecord.md) | 600 | A unit as the save keeps it (54 records at g_UnitSaveData; copied whole into the save slot at +1304 + 600 n). |
| [UnitSaveRecordEggFields](../structs/UnitSaveRecordEggFields.md) | 600 | The save record bytes that make a monster an egg (g_UnitSaveData, 600 bytes per record). |
| [UnitWorkRecord](../structs/UnitWorkRecord.md) | 512 | The working copy of a unit: the 21 battle units (g_BattleUnits) and temporary copies for previews and the job screens. |

## Globals (9)

| Name | Address | Type | Summary |
|---|---|---|---|
| [g_BattleEntrySource](../globals/g_BattleEntrySource.md) | `0x141856930` | `unit data` | 16 bytes: dword +0 the battle key (set from scene variable 50 by BattleLoad_StepFresh, read by Battle_GetEntryBlock and Battle_BuildEntryUnits as the OverrideEntryData key), qword +8 the base of the loaded entry data... |
| [g_CurrentSpawnEntry](../globals/g_CurrentSpawnEntry.md) | `0x1411A3868` | `unit data` | Pointer to the spawn entry being built: set by Battle_PlaceEntryUnits and sub_1402841D0 before each Unit_BuildFromRecord; Unit_ApplySpawnRecord copies its bytes +33..+39 into unit +407..+413, and... |
| [g_SelectedCharaSkin](../globals/g_SelectedCharaSkin.md) | `0x1411A7550` | `uint16` | The selected character skin: its high byte is the skin CharaColorSkin_Resolve returns. |
| [g_UnitEquipOverride](../globals/g_UnitEquipOverride.md) | `0x14184A680` | `uint16[]` | Five override equipment words per unit, ten bytes per unit index: when the pair is non-zero the equip pickers use it in place of the unit record's own hand words. |
| [g_UnitSaveData](../globals/g_UnitSaveData.md) | `0x1411A7D10` | `data` | 54 x 600 bytes; builder sub_140275C70 -> sub_140275B84 -> sub_140276758 |
| [qword_141801100](../globals/qword_141801100.md) | `0x141801100` | `PartyUnitB *` | Pointer to a 640-byte scratch party record (unk_143749CA0). |
| [tbl_AbilityEventPairs](../globals/tbl_AbilityEventPairs.md) | `0x14071F090` | `data` | Pairs of a character byte (signed word, -1 ends the list) and a scene variable (word), 15 pairs: when a unit is dismissed on the Status screen, JobChange_PreviewScreenStep writes 12 into the variable of every pair... |
| [tbl_CharacterMessageRows](../globals/tbl_CharacterMessageRows.md) | `0x140680DB0` | `data` | Rows of three character bytes, 73 rows (the walk ends at 0x140680E8B); the row a character byte is found in is added to a message base by AfterBattle_ListBraveFaithWarnings and AfterBattle_ListLeavingUnits. |
| [tbl_CharacterStateVars](../globals/tbl_CharacterStateVars.md) | `0x140680E90` | `data` | Story characters' state variables: rows of eight bytes (three character numbers, then the scene variable number, each a 16-bit word), read by Party_WriteCharacterStateVar through the variable word; 11 rows, the walk... |

## Registries (4)

| Name | Summary |
|---|---|
| [NewUnitStartRows](../registries/NewUnitStartRows.md) | The four start rows that Unit_RollStartingStats reads: base and random span of the five stat accumulators in whole raw units, and the seven starting equipment words; a new unit's row is its kind (gender), never its job. |
| [UnitEventFlagBit](../registries/UnitEventFlagBit.md) | The bits of the unit flag word at battle unit +504, which the battle build stores from the entry override row: one bit per flag byte (OverrideEntryData +0x8E..+0x97 and +0x99), plus bit 11 set by the equipment build. |
| [UnitIdentityIds](../registries/UnitIdentityIds.md) | A unit is identified by its marker (save record +0, the character template), not by its job (+2): the job changes, the marker stays. |
| [VoicePatternLinkTags](../registries/VoicePatternLinkTags.md) | The tags of the typed reference in CharaName's link column (VoicePatternSituation_Resolve). |

## Observed behaviours (23)

| Name | Scope | Summary |
|---|---|---|
| [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md) | engine (every reader of the character byte) | The character byte is read in bands, and the bands are not the same for every reader: 1..3 is the leader; below 0x4A (1..73) a story character for the face, errand, roster and own-skillset readers; below 0x80 a story... |
| [CharacterNumberIsAlsoItsJobAndShape](../behaviors/CharacterNumberIsAlsoItsJobAndShape.md) | engine (what one character byte stands for) | A story character's byte is at the same time its own job's id, its sprite shape and its row in the face, portrait code and CharaName tables: the game has no separate list of characters. |
| [CharacterNumbersAboveTheGenericOnes](../behaviors/CharacterNumbersAboveTheGenericOnes.md) | engine data (character bytes 131..255, event unit numbers) | Above the generic markers 128..130 the stock data uses only 162..169 as character bytes, and only in the fifth entry file (keys from 512); 162 and 163 are story characters whose name rows, job names and texts are... |
| [CharaNameVoices](../behaviors/CharaNameVoices.md) | engine (nxd.CharaName's voice link, all 1024 rows) | Each CharaName row names a voice in its link column: a fixed voice pattern (kind 124 and the pattern) or a VoicePatternSituation set the story picks from (Ramza, Delita, Argath, Zalbaag, Gaffgarion, Marach, Wiegraf... |
| [EggsAreCountedDownAndLaidOncePerCalendarStep](../behaviors/EggsAreCountedDownAndLaidOncePerCalendarStep.md) | engine (Egg table, save records) | Once per calendar step every egg record counts down and hatches at 0; then a random roll may add a new egg from a monster parent. |
| [EntryAbilityListsOfPreplacedUnits](../behaviors/EntryAbilityListsOfPreplacedUnits.md) | engine (battle unit build) | A pre-placed unit's OverrideEntryData row can name abilities its skillsets start with learned and abilities that the learning pass leaves out, and can turn off the JP cost of the learning. |
| [EntryGrowthBonusesByPlayMode](../behaviors/EntryGrowthBonusesByPlayMode.md) | engine (battle unit build) | A pre-placed unit's OverrideEntryData row can hold four arrays indexed by the play mode that add to the unit's HP and Speed growth pairs, and one word that adds to its final Speed. |
| [GeneratedUnitPassivesReadOnlySlots16To21](../behaviors/GeneratedUnitPassivesReadOnlySlots16To21.md) | engine (generated units) | A generated unit's 'random' reaction, support or movement request picks among slots 16..21 of the generic jobs' skillsets only, testing the third learned byte; a passive in another slot is never picked for it. |
| [GuestRecordsHoldOnlyStoryCharacters](../behaviors/GuestRecordsHoldOnlyStoryCharacters.md) | engine (guest records 50..53) | Only a unit whose character byte is below 0x80, or 162 / 163, can be stored in a guest record: for any other byte the guest flag is dropped when the unit is written back. |
| [JobRowByteFortyEightIsCopiedToTheUnitAtBuild](../behaviors/JobRowByteFortyEightIsCopiedToTheUnitAtBuild.md) | engine (job table) | The last byte of the 49-byte job row is read when a unit's job state is built: it is copied to the unit work record and read from there by the dragon formulas, so it is not an unread byte. |
| [NameNumberReaders](../behaviors/NameNumberReaders.md) | engine (every reader of the name number) | The name number (save record +0x230, battle unit +508, the row of the CharaName table) chooses the name shown, the voice, the unit's help line and some story tests; it is kept apart from the name text (save record... |
| [PassiveAbilitiesAreAPerUnitBitMap](../behaviors/PassiveAbilitiesAreAPerUnitBitMap.md) | engine (battle unit record) | A battle unit's reactions, supports and movement abilities are kept as an 88-bit map (ids 422..509) in bytes +0x94..+0x9E of its record, rebuilt from the innate ability words and the three equipped words; the game's... |
| [PerJobSlotStateLayouts](../behaviors/PerJobSlotStateLayouts.md) | engine (party, battle and save unit records) | Per-job state (learned flags, level nibbles, JP, total JP) sits in several unit layouts at different offsets, indexed by the job slot that Job_IdToIndex returns. |
| [PreplacedUnitsStartWithOneByteItems](../behaviors/PreplacedUnitsStartWithOneByteItems.md) | engine (scripted battle entries) | A pre-placed unit of a scripted battle takes its starting equipment from one-byte item ids, so no item above id 255 can be a starting item. |
| [RecruitedMonsterLosesItsPassives](../behaviors/RecruitedMonsterLosesItsPassives.md) |  | A monster joins with the reaction, support and movement ability it fought with, and the menus drop them. |
| [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md) | engine (fixed character bytes) | Besides the bands, the code tests a few character bytes by value: 15 and 72 (one character in two forms), 25, 30, 31, 42, 162 and 163. |
| [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md) | engine (party membership of story characters) | Twelve story characters have a scene variable of their own (974..1013) that the game writes when the character leaves or comes back: 12 dismissed or refused, 13 left with low Brave, 14 left with high Faith, 15 lost... |
| [StoryCommandLearnedBitsAtJobIndexZero](../behaviors/StoryCommandLearnedBitsAtJobIndexZero.md) | engine (battle ability lists, AI, crystal roll) | A story character keeps the learned bits of its own job at job index 0, where a generic unit keeps Squire's; the battle lists find them through the unit's own command (+402), and a command set that is neither a... |
| [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md) | engine (faces, errands, roster, own skillset) | A second story-character test, byte below 0x4A or 162 / 163, decides the face, whether an errand may take the unit, which units some roster lists skip, the dismiss line and the unit's own skillset. |
| [TheLeaderIsCharacterByteOneToThree](../behaviors/TheLeaderIsCharacterByteOneToThree.md) | engine (leader tests) | The leader is the unit whose character byte is 1, 2 or 3 (one byte per chapter form). |
| [UnitEventFlagWord](../behaviors/UnitEventFlagWord.md) | engine (battle unit table) | A battle unit's dword +504 holds one bit per OverrideEntryData flag byte (bits 0..10) and bit 11 from the equipment build. |
| [UnitsAreFoundByTheirCharacterByte](../behaviors/UnitsAreFoundByTheirCharacterByte.md) | engine (lookups by character byte) | Several parts of the game find a unit by its character byte alone: scene scripts and battle conditions name story characters by it, a battle entry builds a party member from the first save record with its byte, a... |
| [WarriorsGuildCandidatesAreMadeEachVisit](../behaviors/WarriorsGuildCandidatesAreMadeEachVisit.md) | engine (Warriors' Guild recruit list) | The Warriors' Guild's recruit list is 15 candidate records of 564 bytes at 0x1408E6CB0 (the first 564 bytes of a save record's layout), made by Guild_MakeCandidates once per visit of the town (at the first Recruit... |

## Tables (1)

| Name | Storage | NXD table id | Rows | Summary |
|---|---|---|---|---|
| [UnitEquipOverride](../tables/UnitEquipOverride.md) | Executable (filled at run time) |  |  | Five override equipment words per unit, ten bytes per unit index: when the pair is non-zero the equip pickers use it in place of the unit record's own hand words. |
