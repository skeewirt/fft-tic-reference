# Unit_ListLearnedSetAbilities

- **Address:** `0x14030E368`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char *__fastcall Unit_ListLearnedSetAbilities(unsigned int a1, unsigned __int8 a2, _WORD *a3, __int64 a4, unsigned __int8 *a5, __int64 a6, __int64 a7, __int64 a8)`
- **Callers:** BattleMenu_BuildCommandList, sub_14027F270, BattleMenuB_BuildCommandList, Unit_CommandHasUsable, Unit_ListItemCommandItems, Unit_ListThrowableItems, sub_14030E94C, Unit_ListArithmeticksSpells, Unit_GetGeomancyAbility, Unit_ListIaidoItems, Unit_ListAimAbilities
- **Callees:** Skillset_GetAbility, Job_IdToIndex, AbilityAction_GetRecord, sub_14030DB88, TurnList_FindChargeLanding, sub_14030FFC4, __security_check_cookie

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the list of ability ids (with cost and availability arrays) a unit has for command/skillset a2; the shared worker of the per-command list functions.

## Behavior

- V: a2 selects the skillset: 5..0x17 map by index (a2 - 5), 0xE0 via Job_IdToIndex(160), else it must equal the unit's byte +18 or +402; the available-slot mask comes from the unit's bytes +162..+164 (3 per job index).
- V: loops 16 slots (`v20 < 16`) with Skillset_GetAbility(a2, slot); ids 1..0x16F take cost data from AbilityAction_GetRecord like Unit_ListUsableAbilities.
- V: ids 406..413: the byte read from byte_140789280 at offset id*2 - 0x32C, after a range check that subtracts 0x196 from the id and skips results above 7 (unsigned), yields the kind4 byte 0 as cost, at 0x14030E5D9.
- V: outputs a3 ids (0xFFFF terminated), a5 cost bytes and side arrays a4, a7, a8; returns the count.
- V (2026-11-10; corrects the first bullet): the learned-slot mask for the skillset a2 is chosen so: a skillset 5..0x17 uses job index a2 - 5; 0xE0 uses Job_IdToIndex(160); a skillset equal to the unit's byte +18 or +402 (the primary set or the own command, see below) uses index 0; for any other skillset, and for any monster unit (byte +6 mask 0x20), and when the index found is -1, the mask is set to all 24 bits, so every slot counts as learned (it is not the Squire bits).
- V: its Charge test is at 0x14030E5D3.
- V (live 2026-11-10): the learned-bit group is chosen at the join 0x14030E55A; for a skillset id above 226 that is the unit's primary or secondary skillset the game's group 0 applies (an Archer's Squire bits were seen).
- V (2026-12-06): the slot test is `(0x800000 >> slot) & mask` (0x14030E484..0x14030E490), so a slot of 24 or more would always read unlearned; the loop ends at the compare of the slot (r14d) with 16 at 0x14030E648; the unit index is the u32 at rsp + 0x28 of its frame.
- V: callers and their list room: the battle menu builders BattleMenu_BuildCommandList and BattleMenuB_BuildCommandList (kind-0 commands) write straight into the menu object (g_ListAlias: the id words at +0, side byte arrays at +492, +574, +656, +738, +820, 82 bytes apart, 80 entries each, all reset by the builder first); Unit_CommandHasUsable a 72-word list; sub_14027F270 (it reads only the Jump ids 394..405 for the longest range), Unit_ListItemCommandItems, Unit_ListThrowableItems, Unit_ListArithmeticksAbilities, Unit_ListArithmeticksSpells and Unit_GetGeomancyAbility a 20-word stack list (19 entries and the terminator); Unit_ListIaidoItems a 16-word list; Unit_ListAimAbilities two 16-byte side arrays of its own.
- V (seen live 2026-12-06, a command list with 32 learned actions): the battle Abilities sub-list shows 5 rows with a scroll bar and takes every entry; UP on the first row wraps to the last.
- V: its byte lists, per entry: a4 (the menu object's +492) = the MP cost (action row +13, halved when unit +0x99 bit 7 is set), a5 (+574) = the charge time (row +12 & 0x7F, halved or zeroed by unit +155 bits 0x08 / 0x04 unless row +5 bit 0x04), a7 (+656) = flag bits from row +5 (bit 0x02: stopped by Silence), a8 (+738) = TurnList_FindChargeLanding's answer; a Charge ability (406..413) takes its time from the kind4 table and cost 0.
- V: for any other id (368..405 and 414 up) only the word is stored: the four bytes of the entry stay as the caller left them.
- V: the MP cost is read at 0x14030E4FE and halved by the compare at 0x14030E50A.
- V (2026-12-11): r11 is set to 0 before the slot loop and kept across each Skillset_GetAbility call (which never writes it): the compare of the unit's Toad byte with r11b at 0x14030E4A5 needs it 0 (else only ability 29 passes and the list is empty).
- V: +402 is the unit's own command (UnitWork_ApplyJobRow: the own job's command set for a character byte below 0x4A or 162 / 163, else 0), not the secondary; the secondary set sits at +19.
- V (seen live 2026-12-13, a unit with the generic female byte and +402 = 0, as a Knight with set 29 (Holy Sword): at +19 and no bit set at index 0): the battle Abilities list showed all five Holy Sword abilities; with +402 = 29 the command showed 'Unable to use'; with slot 0 of index 0 set (+0xA2 |= 0x80) it listed Judgment Blade alone.
- I: a story character keeps its own job's bits at index 0 (Job_IdToIndex maps every job below 74 to 0), and +402 lets it use its own command as a second command with those bits.

## State touched

- Calls: [Skillset_GetAbility](Skillset_GetAbility.md), [Job_IdToIndex](Job_IdToIndex.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [sub_14030DB88](sub_14030DB88.md), [TurnList_FindChargeLanding](TurnList_FindChargeLanding.md)

## Referenced by

- Appears in flows: [AbilityLifecycle](../flows/AbilityLifecycle.md)
- Called by: [BattleMenuB_BuildCommandList](BattleMenuB_BuildCommandList.md), [BattleMenu_BuildCommandList](BattleMenu_BuildCommandList.md), [Unit_CommandHasUsable](Unit_CommandHasUsable.md), [Unit_GetGeomancyAbility](Unit_GetGeomancyAbility.md), [Unit_ListAimAbilities](Unit_ListAimAbilities.md), [Unit_ListArithmeticksSpells](Unit_ListArithmeticksSpells.md), [Unit_ListIaidoItems](Unit_ListIaidoItems.md), [Unit_ListItemCommandItems](Unit_ListItemCommandItems.md), [Unit_ListThrowableItems](Unit_ListThrowableItems.md), [sub_14027F270](sub_14027F270.md), [sub_14030E94C](sub_14030E94C.md)
- Observed behaviours: [BattleAbilityListBuffersHold20Words](../behaviors/BattleAbilityListBuffersHold20Words.md), [BattleAbilityListReadsLearnedBitsThroughAPointerPastTheGroup](../behaviors/BattleAbilityListReadsLearnedBitsThroughAPointerPastTheGroup.md), [BattleAbilityListsReadOnlySlots0To15](../behaviors/BattleAbilityListsReadOnlySlots0To15.md), [HalfOfMpHalvesInSixPlaces](../behaviors/HalfOfMpHalvesInSixPlaces.md), [JumpReachTakesTheLargest](../behaviors/JumpReachTakesTheLargest.md), [LearnedAbilityBitFollowsTheSlot](../behaviors/LearnedAbilityBitFollowsTheSlot.md), [ShortChargeHalvesTheChargeTime](../behaviors/ShortChargeHalvesTheChargeTime.md), [StoryCommandLearnedBitsAtJobIndexZero](../behaviors/StoryCommandLearnedBitsAtJobIndexZero.md), [StoryTestBelowSeventyFourOrOneSixtyTwoAndThree](../behaviors/StoryTestBelowSeventyFourOrOneSixtyTwoAndThree.md), [TurnOrderListsAreCopiedNotShared](../behaviors/TurnOrderListsAreCopiedNotShared.md), [UsableAbilityListLearnedBitGroup](../behaviors/UsableAbilityListLearnedBitGroup.md)
- Reads tables: [AbilityKind4_Charge](../tables/AbilityKind4_Charge.md)

## Notes

The name is ours (the database label was sub_14030E368).

Same body as Unit_ListUsableAbilities apart from the skillset resolution prologue.

## Open questions

?
