# BraveStoryVoice_SetVoiceDelay

- **Address:** `0x1401E3F18`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BraveStoryVoice_SetVoiceDelay(...)`
- **Callers:** sub_1402AAA50
- **Callees:** NxdRegistry_Find, NxdTable_GetEntryByKeys2, NxdEntry_GetRow, PanzerText_PlayLineVoice, sub_1401D79EC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reads the delay of a story line's voice from the BraveStoryVoice row and arms the countdown, or plays the voice at once when the delay is 0.

## Behavior

- V: reads the row float +0xC (column voice_delay, 0x1401E3FB2) and stores it at the battle message object's +28 (qword_143CD9E48); when the value is below about 1.2e-7 the line's voice is played immediately through PanzerText_PlayLineVoice.

## State touched

- Calls: [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetEntryByKeys2](NxdTable_GetEntryByKeys2.md), [NxdEntry_GetRow](NxdEntry_GetRow.md), [PanzerText_PlayLineVoice](PanzerText_PlayLineVoice.md)

## Referenced by

- Observed behaviours: [StoryVoiceDelayBeforeLine](../behaviors/StoryVoiceDelayBeforeLine.md)

## Notes

Name is ours.

## Open questions

None recorded.
