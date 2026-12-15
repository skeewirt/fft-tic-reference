# SoundBase_LoadSequences

- **Address:** `0x14053EC60`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SoundBase_LoadSequences(SoundBase *sound)`
- **Callers:** not recorded
- **Callees:** sub_140503700, sub_1404FDB80, sub_1404FDC00, sub_1404FDB30, sub_140504640, sub_1404FCEE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads every Sequence referenced by a sound's SoundSequenceInfo table into the sound's runtime sequence list.

## Behavior

- V: gets the bank through sub_140503700, then the SequenceChunk with sub_1404FDB80; wraps the Sound header as SabFile::Sound.
- V: loops while the int array at sound+1560..+1688 is non-negative: takes the SoundSequenceInfo entry for that sequence index through sub_1404FDC00, reads its u16 at +4 as the seq index, resolves the Sequence wrapper with sub_1404FDB30, and calls sub_140504640(sound, sequence).

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

Called when a SoundBase starts from a SAB bank; the SoundSequenceInfo +4 index is the seq chunk index.

## Open questions

None recorded.
