# UnitMessage_Queue

- **Address:** `0x1401E37D4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int UnitMessage_Queue(void *list, int kind, int job, int nameKey, char *textOut, void *result)`
- **Callers:** EventScene_QueueHelpText, sub_1403697DC
- **Callees:** Unit_GetVoicePatternId, UnitHelpMessage_PickLine, UnitCommunMessage_Find, PanzerLabel_Open, PanzerText_PlayLineVoice, Str_Format, sub_1403D4534

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens a line spoken by a unit (a help line or a common line), queues its text and plays or hands back its voice.

## Behavior

- V: kind 1 -> a help line (UnitHelpMessage_PickLine); kind 2 -> a common line (UnitCommunMessage row, +0x8 is the label).
- V: the opened text is appended to the list, its line text is formatted into the 0x208-byte output buffer, and the caller's result record receives (resource id +40, line) or the voice is played at once with PanzerText_PlayLineVoice.

## State touched

- Calls: [Unit_GetVoicePatternId](Unit_GetVoicePatternId.md), [UnitHelpMessage_PickLine](UnitHelpMessage_PickLine.md), [UnitCommunMessage_Find](UnitCommunMessage_Find.md), [PanzerLabel_Open](PanzerLabel_Open.md), [PanzerText_PlayLineVoice](PanzerText_PlayLineVoice.md), [Str_Format](Str_Format.md)

## Open questions

None recorded.
