# BarProfitMessage_Queue

- **Address:** `0x1401E3130`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `int BarProfitMessage_Queue(void *list, int nameKey, int key, char *textOut, void *result)`
- **Callers:** Errand_ShowResultUnit
- **Callees:** CharaName_GetVoicePattern, PanzerLabel_Open, PanzerText_PlayLineVoice, sub_1401E8AF4, Str_Format, sub_1401E3314, sub_1403D4534, NxdTable_GetEntryByKeys2, NxdRegistry_Find, NxdEntry_GetRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the line a unit speaks when an errand result (the tavern's profit result) is shown: picks one of the row's labels at random.

## Behavior

- V: pattern = CharaName_GetVoicePattern(nameKey); UnitBarProfitResultMessage (table 205) row keyed (pattern, key).
- V: the row's list column (offset from the row start at +0x4, count at +0x8) gives the labels; one is picked at random, opened (PanzerLabel_Open), queued, its text formatted into a global text buffer, and the voice returned or played like UnitMessage_Queue.

## State touched

- Calls: [CharaName_GetVoicePattern](CharaName_GetVoicePattern.md), [PanzerLabel_Open](PanzerLabel_Open.md), [PanzerText_PlayLineVoice](PanzerText_PlayLineVoice.md), [Str_Format](Str_Format.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_UnitBarProfitResultMessageTable](../globals/g_UnitBarProfitResultMessageTable.md)

## Open questions

None recorded.
