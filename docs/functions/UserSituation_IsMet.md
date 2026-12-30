# UserSituation_IsMet

- **Address:** `0x1400FF8A4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `bool UserSituation_IsMet(void *unused, unsigned int situation)`
- **Callers:** BarTop_Setup and about 50 more (JobTree_FillJobRecords, Shop_GetUiRowId, sub_1401607D4, sub_140341094, ...)
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryCount, NxdTable_GetEntryByKeyIndex, NxdEntry_GetRow, UserSituation_TestCheck

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers whether a UserSituation condition (nxd table 90, keyed by situation and entry) holds; the UI asks it to show or lock features.

## Behavior

- V: 0 holds always; otherwise for each entry of the key (NxdTable_GetEntryCount / GetEntryByKeyIndex) it runs the checks of the row (type at +8 + 4k, the union id at +24 + 8k, values at +44 + 4k and +80 + 4k, the IsTrueForSuccess byte at +92 + k) through UserSituation_TestCheck.
- V: a check whose result differs from its IsTrueForSuccess byte moves on to the next entry; reaching a check type 0 first returns false. After the last entry it returns true.
- V: an entry has exactly three check slots k = 0..2: type = row +8 + 4k, subject id = row +0x18 + 8k (the id half of the 8-byte union at +0x14 + 8k), second subject id = row +0x3C + 8k (id half of the union at +0x38 + 8k), value = row +0x2C + 4k and value b = row +0x50 + 4k (both read only for types 3..11, 0 otherwise), IsTrueForSuccess byte = row +0x5C + k. The union type halves (+0x14, +0x1C, +0x24, +0x38, +0x40, +0x48) are never loaded; row +0x0 and +0x4 are not read.
- V: a slot of type 0 means the entry matched all its checks, so the function returns false; an entry whose three slots all matched returns false too; a check whose result differs from its byte moves on to the next entry; no entry matched returns true. Situation 0 returns true.
- M: in the stock data only the entry (1220, 0) uses two checks (types 8 and 8, counter 0 in 450..920 and in 950..1320, bytes 0 and 0), so situation 1220 holds while counter 0 is in either range; no entry uses a third check; three entries have IsTrueForSuccess 1 (type 16).

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeyIndex](NxdTable_GetEntryByKeyIndex.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [UserSituation_TestCheck](UserSituation_TestCheck.md)

## Referenced by

- Called by: [BarTop_Setup](BarTop_Setup.md), [CharaColorSkin_Resolve](CharaColorSkin_Resolve.md), [ChroniclePeriod_ListUnlocked](ChroniclePeriod_ListUnlocked.md), [FacilityTop_BindNodes](FacilityTop_BindNodes.md), [GuideLessons_AnyNewlyUnlockable](GuideLessons_AnyNewlyUnlockable.md), [GuideLessons_UpdateUnlocked](GuideLessons_UpdateUnlocked.md), [GuideList_BuildLessons](GuideList_BuildLessons.md), [Guide_IsUnlocked](Guide_IsUnlocked.md), [Guide_TryAutoShow](Guide_TryAutoShow.md), [JournalList_Build](JournalList_Build.md), [Journal_CheckNewMarks](Journal_CheckNewMarks.md), [LoreDictionary_BuildList](LoreDictionary_BuildList.md), [LoreDictionary_CurrentRow](LoreDictionary_CurrentRow.md), [LoreDictionary_PageCount](LoreDictionary_PageCount.md), [MapRow_SelectVariation](MapRow_SelectVariation.md), [PartyMarker_GetTextureRow](PartyMarker_GetTextureRow.md), [SettlementCond_SituationMet](SettlementCond_SituationMet.md), [StatusScreen_BuildSkinList](StatusScreen_BuildSkinList.md), [TavernRumour_IsAvailable](TavernRumour_IsAvailable.md), [UnitCommunMessage_Find](UnitCommunMessage_Find.md), [UnitHelpMessage_Find](UnitHelpMessage_Find.md), [Unit_GetVoicePatternId](Unit_GetVoicePatternId.md), [VoicePatternSituation_Resolve](VoicePatternSituation_Resolve.md), [WorldMapLocationPanel_Fill](WorldMapLocationPanel_Fill.md), [WorldMapNode_SetLocationState](WorldMapNode_SetLocationState.md), [WorldMapRoute_Refresh](WorldMapRoute_Refresh.md), [WorldMap_ApplyProgressInfo](WorldMap_ApplyProgressInfo.md), [WorldMap_GuideKeyForCursor](WorldMap_GuideKeyForCursor.md), [ZodiacStoneBoard_Setup](ZodiacStoneBoard_Setup.md), [ZodiacStone_AnyMet](ZodiacStone_AnyMet.md), [ZodiacStone_AnyMetAndNew](ZodiacStone_AnyMetAndNew.md), [ZodiacStone_ClearNewMarks](ZodiacStone_ClearNewMarks.md), [sub_1402A20A4](sub_1402A20A4.md)
- Observed behaviours: [TavernErrandsOpenAtSituationCounter450](../behaviors/TavernErrandsOpenAtSituationCounter450.md), [UserSituationRowHasThreeCheckSlots](../behaviors/UserSituationRowHasThreeCheckSlots.md)

## Notes

Name is ours (was sub_1400FF8A4). The row offsets of the slot fields are written in decimal by the code (44 = 0x2C, 80 = 0x50); 0x1C is the type half of the second union, which is never loaded. Situation 3220 (one entry: type 6 on id 0, value 450, IsTrueForSuccess 0) opens the tavern errand row.

## Open questions

? the meaning of the union type 121 in the row (the id is read alone).
