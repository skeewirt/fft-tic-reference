# SoundTrack_RunCommands

- **Address:** `0x14058C570`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int SoundTrack_RunCommands(MaterialTrack *track, float seconds, float *pan)`
- **Callers:** sub_14058DF90, sub_14058E370
- **Callees:** sub_140509D80, sub_1405057D0, sub_14058E240, sub_14058E100, sub_14058E7D0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the commands of one playing Track: the moves of its volume, pitch and panning.

## Behavior

- V: handles the commands 0 to 17; each one is described in format SoundCommandStreams.
- V: the read position is at +40 and the wait timer at +44; the end command sets the byte at +492.
- V: the four oscillators are objects of 112 bytes at +504, +616, +728 and +840 (volume, pitch, pan angle, pan distance). The pan path is kept at +952 and its time at +960.
- V: the results leave through three functions: volume in sub_14058DD90 (held to 0..1), pitch in sub_14058DC00 (held to 1/512..2) and panning in sub_14058D440.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundCommandStreams](../formats/SoundCommandStreams.md)

## Open questions

None recorded.
