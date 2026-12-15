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
- V (2026-12-15, C5.6): PZD voice strings for scenario/battlelines/facilitylines/unitlines name the per-line bank with the locale token omitted for localized en/ja files (plain for monster/unlocalized files). 4,091 of 4,102 scenario strings exist (11 placeholder strings, all listed in docs/reference/audio.md); battlelines 1,181, facilitylines 876 and unitlines 992 all exist. The battlevoice/unitvoice/facilityvoice groups are not in ScionFiles and their paths name no files (they index unlines takes); the movie group's paths also name no files and the audio is the movie voice stream.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md)

## Referenced by

- Appears in flows: [MovieSubtitleStepPerFrame](../flows/MovieSubtitleStepPerFrame.md)
- Called by: [BarProfitMessage_Queue](BarProfitMessage_Queue.md), [BattleMessage_TickVoiceDelay](BattleMessage_TickVoiceDelay.md), [BraveStoryVoice_SetVoiceDelay](BraveStoryVoice_SetVoiceDelay.md), [MovieSubtitles_Step](MovieSubtitles_Step.md), [UnitMessage_Queue](UnitMessage_Queue.md)
- Observed behaviours: [VoiceBankIndex](../behaviors/VoiceBankIndex.md)
- Reads file formats: [PanzerTextFile](../formats/PanzerTextFile.md), [SoundBankSab](../formats/SoundBankSab.md)

## Open questions

None recorded.
