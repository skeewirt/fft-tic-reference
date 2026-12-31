# GameSoundResource_OpenBank

- **Address:** `0x1401D5EB0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundResource_OpenBank(GameSoundResource *res, const char *bank_path, int channel, int sound_id)`
- **Callers:** GameSoundResource_Construct, EventSoundEntry_Append
- **Callees:** sub_140037CA4, Resource_FindOrOpen, sub_140032208, GameSoundResource_Step

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Initialises a 56-byte GameSoundResource: stores channel and sound id, opens the named SAB bank resource and runs the first resource step.

## Behavior

- V: writes channel at res+24 and sound id at res+28, sets state byte +36 to 0, and calls Resource_FindOrOpen(qword_143CD9B88, bank_path, ...) storing the result at res+8.
- V: calls sub_140032208 on the 32-byte local search object and then GameSoundResource_Step(res).
- V: callers pass the bank path in rdx (hidden after the decompiler's one-argument prototype of GameSoundResource_Construct): sound/common/sound.sab for game cues, sound/music/music_%05u.sab for music, sound/common/novel.sab for novel SE, sound/movie/... for movie banks, or a SoundEnhancedResource path for event entries.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md), [GameSoundResource_Step](GameSoundResource_Step.md)

## Referenced by

- Called by: [EventMusic_LoadTrack](EventMusic_LoadTrack.md), [GameSoundResource_Construct](GameSoundResource_Construct.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

The GameSoundResource layout is +0 vtable, +8 bank resource handle, +16 SEAD runtime handle, +24 channel, +28 sound id, +32 event/resource id, +36 state, +37 keep flag, +38 flag, +44/+48 volume/fade (-1.0 unset).

## Open questions

None recorded.
