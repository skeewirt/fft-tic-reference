# VoicePattern_HasSpellMessage

- **Address:** `0x1400F8930`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int VoicePattern_HasSpellMessage(int nameKey, int job, int flag)`
- **Callers:** sub_140233588 (the spell-line task, stops when 0), sub_140238444 (sends battle message kind 5 when non-zero)
- **Callees:** Unit_GetVoicePatternId, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells whether the voice pattern of a unit speaks a line when the unit starts an ability: returns the pattern row's ability_speech byte.

## Behavior

- V: pattern = Unit_GetVoicePatternId(job, nameKey, flag); 0 -> returns 0.
- V: otherwise reads the VoicePattern row (table 185) of the pattern and returns its byte at +0x15.

## State touched

- Calls: [Unit_GetVoicePatternId](Unit_GetVoicePatternId.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_VoicePatternTable](../globals/g_VoicePatternTable.md)

## Referenced by

- Called by: [BattleMsg_AnnounceAction](BattleMsg_AnnounceAction.md)
- Observed behaviours: [NameNumberReaders](../behaviors/NameNumberReaders.md), [SpellLineByVoicePattern](../behaviors/SpellLineByVoicePattern.md), [VoiceBankIndex](../behaviors/VoiceBankIndex.md)

## Notes

Reads the VoicePattern table through its cache global.

## Open questions

None recorded.
