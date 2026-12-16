# SoundBase_StartTrack

- **Address:** `0x14053AF10`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SoundBase_StartTrack(SoundBase *sound, SequenceTrackInfo *track_info, float fade)`
- **Callers:** sub_14053C940
- **Callees:** sub_14050A7B0, sub_140503700, sub_1404FDE60, sub_1404FDE10, sub_14052E890, sub_14052EA70, sub_14053C120, sub_14058E2F0, sub_14058E230, sub_14058E1B0, sub_14058E1C0, sub_14058E0E0, sub_1405057D0, sub_14058E200, sub_14058F970, sub_140505620, sub_14058F920, sub_1404FD780, sub_1404FE1B0, sub_14053BCD0, sub_1404FDEE0, expf, sub_14058E0B0, sub_14058DF90, sub_1404FCEE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts a material track for one sequence track entry: resolves the Track from the trk chunk, builds its material track and applies the SoundBase's ZeroOne parameters.

## Behavior

- V: takes track_info+4 as the track index, reads the TrackChunk through sub_1404FDE60 and the Track wrapper through sub_1404FDE10, and passes them to sub_14052E890(sound+24, bank, track, fade).
- V: on success refreshes the material track (sub_14053C120/sub_14058E2F0/sub_14058E230), reads the ZeroOne parameter blocks from the sound's seq/track data via sub_1404FD780/sub_1404FE1B0, applies each command's value through sub_1404FDEE0 and stores the four resulting floats into the SoundBase parameter fields (+116..+140).
- V: when the track has a fade time, computes the fade/ramp values from sound fields +144/+176/+180/+184 and calls sub_14058DF90; otherwise starts the material with the current parameters.
- V: the Track record's own commands are processed per update by the MaterialTrack runtime (sub_14058DF90 -> SoundTrack_RunCommands), not here; see SoundTrack_RunCommands.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md), [SoundCommandStreams](../formats/SoundCommandStreams.md)

## Notes

This is the Track -> Material step; the track_info argument is the per-track structure built from the sequence command stream. The track's recorded float commands are evaluated on the MaterialTrack runtime afterwards.

## Open questions

None recorded.
