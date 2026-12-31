# Sound_PlayNovelSe

- **Address:** `0x1402BA7C4`
- **Area:** [Resource](../areas/resource.md)
- **Prototype:** `int Sound_PlayNovelSe(uint16_t sound_id)`
- **Callers:** sub_1402F1868
- **Callees:** sub_1401D7808, GameSoundResource_Release, memcpy, GameSoundResource_Construct, sub_1401D7760, sub_14041EF2C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays one of the common novel sound effects by id: it finds a free channel, loads the sound from the shared novel sound bank and starts it.

## Behavior

- V: the argument is the sound id; 0xE0FFFF is an invalid id that returns at once.
- V: it probes seven channels with sub_1401D7808 and takes the first free one.
- V: an occupied channel is released through GameSoundResource_Release before it is reused.
- V: the sound bank path is the string sound/common/novel.sab at 0x1407132F8.
- V: Mem_Alloc obtains the 0x38-byte sound object and GameSoundResource_Construct loads the bank entry into it (rdx = sound/common/novel.sab, r8d = channel 13..19, r9d = the sound id); sub_1401D5EB0 stores channel at +24 and id at +28, opens the bank through Resource_FindOrOpen and runs GameSoundResource_Step.
- V: sub_1401D7760 clears/stops all five layer slots of that channel (for channel 13..19 its layer-2 slot is manager + 664 + 8*channel); the new resource is then stored in that layer-2 slot.
- I: the seven channels are the shared channel numbers 13..19: layer 0 holds effect cues (SoundCue_Play) and layer 2 holds novel SE, so both probe/sub_1401D7808 across all layers.
- ?: the volume and pan values; the two floats are left at -1.0 (unset) after construction.

## State touched

- Calls: [GameSoundResource_Release](GameSoundResource_Release.md), [GameSoundResource_Construct](GameSoundResource_Construct.md), [Mem_Alloc](Mem_Alloc.md)

## Referenced by

- Called by: [EventSoundGroup_Play](EventSoundGroup_Play.md)
- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md), [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

Whole function read (290 bytes). The bank path and the channel loop are the identifying facts.

## Open questions

None recorded.
