# VoicePatternSituation_Resolve

- **Address:** `0x1400F86F4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int VoicePatternSituation_Resolve(int *idRecord)`
- **Callers:** sub_1400F88A4 (CharaName_GetVoicePattern)
- **Callees:** UserSituation_IsMet, NxdTable_GetEntryCount, NxdTable_GetEntryByKeys2, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Turns an id record (a kind word and an id) of a CharaName row into a voice pattern: directly, or by the first met row of a VoicePatternSituation set.

## Behavior

- V: the record holds a word kind at +0 and a dword id at +4. Kind 124 -> returns the id itself.
- V: kind 247 -> walks the VoicePatternSituation (table 196) set of that id from its first row and returns the pattern (+0xC) of the first row whose user_situation (+0x8) is met (UserSituation_IsMet); else 0.

## State touched

- Calls: [UserSituation_IsMet](UserSituation_IsMet.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_VoicePatternSituationTable](../globals/g_VoicePatternSituationTable.md)

## Referenced by

- Called by: [CharaName_GetVoicePattern](CharaName_GetVoicePattern.md)
- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md), [VoicePatternChoice](../behaviors/VoicePatternChoice.md)
- Resolves registries: [VoicePatternLinkTags](../registries/VoicePatternLinkTags.md)

## Notes

The walk goes from the first row; Unit_GetVoicePatternId walks the same set from the last row.

## Open questions

None recorded.
