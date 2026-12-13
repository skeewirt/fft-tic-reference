# Unit_GetVoicePatternId

- **Address:** `0x1401EDD50`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_GetVoicePatternId(int job, int nameKey, ...)`
- **Callers:** sub_1400F8930, sub_1400F8D6C, sub_1401D7874, sub_1401E37D4, sub_1401EDB88 and others
- **Callees:** NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, NxdTable_GetEntryCount, NxdTable_GetEntryByKeys2, UserSituation_IsMet

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the voice pattern id of a unit: from its job row, else by a rule over the CharaName rows.

## Behavior

- V: the Job row's voice_pattern column (+0x1C, Job table 46) when non-zero is returned as the unit's voice pattern id; it is skipped for CharaName ids 115, 117 and 118 unless the job is 0x82.
- V: otherwise the CharaName row's id record (+0xC) decides: kind 124 -> the id at +0x10 is the pattern; kind 247 -> the id names a VoicePatternSituation set, walked from the LAST row down.
- V: with the third argument non-zero, a set row whose byte +0x10 is set is returned at once (its +0xC); otherwise the first row down whose user_situation (+0x8) is met gives the pattern.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [NxdTable_GetEntryCount](NxdTable_GetEntryCount.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [UserSituation_IsMet](UserSituation_IsMet.md)

## Referenced by

- Called by: [UnitHelpMessage_PickLine](UnitHelpMessage_PickLine.md), [UnitMessage_Queue](UnitMessage_Queue.md), [UnitVoice_PlayForUnit](UnitVoice_PlayForUnit.md), [VoicePattern_HasSpellMessage](VoicePattern_HasSpellMessage.md)
- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md), [NameNumberReaders](../behaviors/NameNumberReaders.md), [VoicePatternChoice](../behaviors/VoicePatternChoice.md)

## Notes

Name is ours. A VoicePatternSituation row is 20 bytes (the +0x10 byte is its fifth field).

## Open questions

? what the third argument means to its callers (only its effect is read).
