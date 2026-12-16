# SoundBase_AddSequence

- **Address:** `0x140504640`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall SoundBase_AddSequence(SoundBase *sound, SabFile::Sequence *sequence)`
- **Callers:** SoundBase_LoadSequences, sub_14053F630, sub_14053FC60, sub_1405401D0, sub_140540730, sub_1405047B0
- **Callees:** sub_14052E060, sub_14052E1C0, sub_1404FDDF0, sub_1404FD520, sub_140509490, sub_140508FE0, sub_140508F30, sub_140509520, sub_140508CE0, sub_140508D80, sub_14053C370

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Creates the runtime sequence object for one SabFile::Sequence and refreshes the SoundBase's sequence/track state.

## Behavior

- V: returns -1 unless sound+24 is non-zero and not 7 or 8.
- V: allocates a runtime sequence with sub_14052E060(sound+1168 slot, bank, sequence), initialises it with sub_14052E1C0, compares the Sequence header +4 key via sub_1404FD520 against the sound's default key (sub_1404FDDF0 on the Sound header, +120) and, on equality, stores the sequence pointer at sound+1504.
- V: then runs the sequence/track refresh routines sub_140509490, sub_140508FE0, sub_140508F30, sub_140509520 (for slots 0 and 1), sub_140508CE0, sub_140508D80 and sub_14053C370.

## Referenced by

- Observed behaviours: [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md), [SoundTakeSelection](../behaviors/SoundTakeSelection.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

V: the default-key match does not choose takes in stock data: Sound +120 is 0xFFFF and version-4 Sequence keys are not 0xFFFF, so sound+1504 stays null; take choice belongs to the Sound subclass selector (behavior SoundTakeSelection).

## Open questions

None recorded.
