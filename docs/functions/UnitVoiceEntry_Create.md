# UnitVoiceEntry_Create

- **Address:** `0x1401D9AE0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *UnitVoiceEntry_Create(void *list, int pattern, float delay, int cue)`
- **Callers:** UnitVoice_Request
- **Callees:** Resource_FindOrOpen, sub_140037CA4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds a unit voice entry for a pattern and links it into the unit voice list.

## Behavior

- V: allocates a 72-byte list node; the object starts at node +16. Vtable ffto::Game::Sound::UnitVoice at +0; +8 = the voice bank opened (Resource_FindOrOpen) from the pattern's unit_path; +28 = the cue (only when the bank opened); +20 = delay; +16 = 20.0 (a lifetime after play); +24 = the pattern; +40 = the (empty) list of playing sound handles.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md)
- Writes: [UnitVoiceEntry](../structs/UnitVoiceEntry.md)

## Referenced by

- Called by: [UnitVoice_Request](UnitVoice_Request.md)
- Observed behaviours: [VoiceBankIndex](../behaviors/VoiceBankIndex.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

The object layout is the structure UnitVoiceEntry.

## Open questions

? the lifetime (I): the 20.0 starts counting down only while no cue is pending.
