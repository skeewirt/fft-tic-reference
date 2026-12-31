# GameSoundResource_StartCue

- **Address:** `0x1401D736C`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundResource_StartCue(GameSoundManager *manager, unsigned channel, int sound_id)`
- **Callers:** sub_1401D80A8, SoundCue_Play
- **Callees:** GameSoundResource_Release, Mem_Alloc, GameSoundResource_Construct, sub_1401D7760, ?_Xlength_error@std@@YAXPEBD@Z

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Replaces the layer-0 resource on a channel with a new common-bank cue and links it into the manager's active resource list.

## Behavior

- V: if manager + 296 + 8*channel already holds a resource, it releases it with GameSoundResource_Release and clears the slot.
- V: allocates 56 bytes with Mem_Alloc and constructs it with GameSoundResource_Construct; the constructor receives rdx = "sound/common/sound.sab", r8d = channel and r9d = sound id and calls GameSoundResource_OpenBank.
- V: on success calls sub_1401D7760(manager, channel) to clear the channel's five layer slots, allocates a 24-byte node through the allocator at manager+272, links it into the list sentinel manager+280 (count +288), and writes the new resource at manager + 296 + 8*channel (layer 0).

## State touched

- Calls: [GameSoundResource_Release](GameSoundResource_Release.md), [Mem_Alloc](Mem_Alloc.md), [GameSoundResource_Construct](GameSoundResource_Construct.md)

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

This is the routine SoundCue_Play's open question asked about; it only touches layer 0 of the selected channel, while clearing all layers first.

## Open questions

None recorded.
