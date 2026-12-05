# TablesAndTheirReaders

- **Kind:** registry
- **Area:** [Data access](../areas/data.md)
- **Resolved by:** [NxdRegistry_Find](../functions/NxdRegistry_Find.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which functions read some character, animation, battle and texture tables (table id, cache global), found by a census of every NxdRegistry_Find and UITable_* call site; only the tables of this round are listed.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="chara"></a>274 | `Chara` |  | V | JobTree_FillJobRecords, PreviewUnit_BuildRecord, PreviewUnit_BuildSpriteRecord, Unit_GetSpriteSetId (key 0x112), sub_1402C1628 (cache qword_143CDA890): each reads only the dword +4. |
| <a id="characolorskin"></a>276 | `CharaColorSkin` |  | V | CharaColorSkin_Resolve, StatusScreen_BuildSkinList. |
| <a id="characontrolid"></a>218 | `CharaControlId` |  | V | CharaRender_LoadMapLights, OverrideEntry_FillUnitEntry, ScenarioSetup_ApplyRecord (cache qword_143CD9F40). |
| <a id="charaname"></a>93 | `CharaName` |  | V | CharaName_GetDisplayName, Unit_GetVoicePatternId, CharaName_GetVoicePattern (cache qword_143CDA3A0). |
| <a id="charanimseq0"></a>108 | `CharAnimSeq0` |  | V | CharaAnim_ReadStep only (cache qword_143CD9FE8); CharAnimSeq1..7 are ids 112, 113, 114, 248, 115, 116, 117 (caches qword_143CD9FF8, FF0, 143CDA008, A000, A018, A010, A020). |
| <a id="charshape"></a>174 | `CharShape` |  | V | Eleven functions (cache g_CharShapeTableCache). |
| <a id="egg"></a>310 | `Egg` |  | V | Party_EggUpkeep (cache qword_143CDA870). |
| <a id="entryarea"></a>244 | `EntryArea` |  | V | Deployment_LoadAreaPlacement (cache qword_143CDA300). |
| <a id="entryno"></a>109 | `EntryNo` |  | V | SortieConfirm_GetRow, BattleSpoils_Collect, Battle_AwardUnitJp (cache qword_143CDA3E8). |
| <a id="overrideabilityactiondata"></a>247 | `OverrideAbilityActionData` |  | V | AbilityAction_BuildWorkingCopy (cache qword_143CDA888). |
| <a id="overrideentrydata"></a>96 | `OverrideEntryData` |  | V | Read through cache qword_143CDA728. |
| <a id="refinedbgtexture"></a>71 | `RefinedBgTexture` |  | V | MapTextures_LoadMapSlots, MapTextures_NameOfFrame, MapTextures_SlotVariantCode (cache qword_143CD9FB8). |
| <a id="refinedvfxtexture"></a>202 | `RefinedVFXTexture` |  | V | Read through cache qword_143CD9F88 (EffectNxd_LoadRow and the flag readers). |
| <a id="charclut"></a>210 | `CharCLUT` |  | V | CharClut_GetColorSkin, CharClut_ApplyToPalette (cache qword_143CDA6A8). |
| <a id="battle"></a>83 | `Battle` |  | V | No code fetches this table at all. |

## Behavior

- V: the only non-constant table ids among the call sites are CreditRoll_Step (307 / 308) and sub_1402A876C (61). The 12 functions that touch g_NxdRegistry without calling NxdRegistry_Find only test or tear down the registry; the FNV-1a seed of the registry hash is not inlined anywhere else.

## Referenced by

- Observed behaviours: [CharacterAndEffectColumnsNoCodeReads](../behaviors/CharacterAndEffectColumnsNoCodeReads.md)

## Notes

Table numbers are the ids the code passes.

## Open questions

? who would read Battle (83).
