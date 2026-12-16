# SoundBase_LoadSequences

- **Address:** `0x14053EC60`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SoundBase_LoadSequences(SoundBase *sound)`
- **Callers:** vtable slot 35 of RandomSound (0x14063e540), called from sub_1405044E0
- **Callees:** sub_140503700, sub_1404FDB80, sub_1404FDC00, sub_1404FDB30, sub_140504640, sub_1404FCEE0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the SoundSequenceInfo entries listed in the sound's selected-index array (sound+1560..1688) into the runtime sequence list.

## Behavior

- V: gets the bank through sub_140503700, then the SequenceChunk with sub_1404FDB80; wraps the Sound header as SabFile::Sound.
- V: loops while the int array at sound+1560..+1688 is non-negative: takes the SoundSequenceInfo entry for that sequence index through sub_1404FDC00, reads its u16 at +4 as the seq index, resolves the Sequence wrapper with sub_1404FDB30, and calls sub_140504640(sound, sequence).
- V: this is the virtual slot-35 (+0x118) loader of RandomSound (vtable 0x14063e540); it does not walk the SoundSequenceInfo table itself. RandomSound_SelectTakes fills the list at sound+1560 first, then sub_1405044E0 calls this loader.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md), [SoundTakeSelection](../behaviors/SoundTakeSelection.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

Contrast Sound kind 1 (base sub_1405047B0 loads every SoundSequenceInfo entry); see behavior SoundTakeSelection.

## Open questions

None recorded.
