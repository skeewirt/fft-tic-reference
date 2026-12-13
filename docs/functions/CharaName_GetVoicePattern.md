# CharaName_GetVoicePattern

- **Address:** `0x1400F88A4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int CharaName_GetVoicePattern(int nameKey)`
- **Callers:** sub_1401585EC, sub_1401E3130 (BarProfitMessage_Queue)
- **Callees:** VoicePatternSituation_Resolve, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the voice pattern of a named character: the CharaName row's pattern record resolved by VoicePatternSituation_Resolve.

## Behavior

- V: CharaName (table 93) row of nameKey; returns VoicePatternSituation_Resolve(row + 0xC) (the id record is the row's kind word and id).

## State touched

- Calls: [VoicePatternSituation_Resolve](VoicePatternSituation_Resolve.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)

## Referenced by

- Called by: [BarProfitMessage_Queue](BarProfitMessage_Queue.md)
- Observed behaviours: [CharaNameVoices](../behaviors/CharaNameVoices.md), [VoicePatternChoice](../behaviors/VoicePatternChoice.md)

## Open questions

None recorded.
