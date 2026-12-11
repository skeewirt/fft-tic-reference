# PanzerText_PlayLineVoice

- **Address:** `0x1401DA210`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void PanzerText_PlayLineVoice(void *list, void *panzerText, int line)`
- **Callers:** MovieSubtitles_Step, EventVoice_PlayTask, UnitMessage_Queue, BarProfitMessage_Queue, sub_140136B68, sub_1401627B8, sub_1401E3390, sub_1401E3F18
- **Callees:** Resource_FindOrOpen, sub_140037CA4, sub_1401DAB54, sub_140099DCC, sub_140099E80, sub_1403D4534, sub_1404F7D10

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts the voice of one line of a Panzer text, unless that line's voice already plays.

## Behavior

- V: when the line's voice string (line +0x10) is non-empty and no voice for that line is playing, creates a ffto::Game::Message::PanzerVoice (voice bank opened with Resource_FindOrOpen) and starts it.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md)

## Referenced by

- Appears in flows: [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md)
- Called by: [BarProfitMessage_Queue](BarProfitMessage_Queue.md), [BattleMessage_TickVoiceDelay](BattleMessage_TickVoiceDelay.md), [BraveStoryVoice_SetVoiceDelay](BraveStoryVoice_SetVoiceDelay.md), [MovieSubtitles_Step](MovieSubtitles_Step.md), [UnitMessage_Queue](UnitMessage_Queue.md)
- Reads file formats: [PanzerTextFile](../formats/PanzerTextFile.md)

## Open questions

None recorded.
