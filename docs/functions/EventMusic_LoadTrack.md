# EventMusic_LoadTrack

- **Address:** `0x1401D7450`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `int64_t EventMusic_LoadTrack(int64_t obj, uint32_t channel, int32_t track)`
- **Callers:** EventScript_Run, at 0x14023D6D7, in the default branch of the switch that also has the cases 0x7F, 0x80 to 0x83 and 0x85; that branch is reached for opcode 0x84 and the call passes channel 9 and the operand plus 44. Also sub_1402BAB78 (at 0x1402BAC2B). One data reference at 0x143D35B6C.
- **Callees:** Jingle_Play, `GameSoundResource_Release`, Str_Format, Mem_Alloc, `GameSoundResource_Construct` (which calls GameSoundResource_OpenBank), GameSoundManager_ClearChannel (which calls sub_14009B550 and, for channel 8 only, `sub_1401D9784`)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Starts background music track number `track` on channel `channel` of the global sound object, which is the body of opcode 0x84 with channel 9: a cache hit is handed to a replay helper, and a miss replaces that channel's resource with a new 56-byte resource for the track.

## Behavior

- V: forms the key `track + 1` (for opcode 0x84, operand + 45) and hashes its four bytes with 64-bit FNV-1a (offset basis 0xCBF29CE484222325, prime 0x100000001B3).
- V: looks the key up in the hash table at `obj + 1432`. The bucket is the hash AND the qword at `obj + 1456`; the chain is walked from the node at bucket +8 by following the qword at node +8 until the bucket's stop pointer. A node holds the key as a dword at +16 and a value as a dword at +20. The table's sentinel is `obj + 1408`; a chain that ends there, or at null, is a miss.
- V: on a hit it calls `Jingle_Play(obj + 1384, node + 20)` and returns 0. Nothing else in this routine runs on a hit: the channel slot and the entry list are not changed.
- V: on a miss it reads the pointer at `obj + 8 * channel + 480`, which is `obj + 552` for channel 9. When that pointer is not null it releases it with `GameSoundResource_Release` and writes 0 to that slot.
- V: formats the text 'sound/music/music_%05u.sab' with the track number into a 260-byte stack buffer using Str_Format; the buffer is the path argument of the constructor below.
- V: allocates 56 bytes with Mem_Alloc (heap at qword_140C696D0 + 32, alignment 8) and constructs the resource with `GameSoundResource_Construct`. The constructor sets the vtable to GameSoundResource_140713440, zeroes the qwords at +8 and +16, the qword at +24, the dword at +32 and the word at +37, sets the floats at +44 and +48 to -1.0, and calls GameSoundResource_OpenBank with the path, channel and sound id it was given in rdx, r8d and r9d.
- V: if the constructor returns a non-null pointer, calls `GameSoundManager_ClearChannel(obj, channel)`. That helper goes over five pointers at `obj + 296 + 8 * channel + 184 * k` for k from 0 to 4 (for channel 9 these are obj+368, obj+552, obj+736, obj+920 and obj+1104). For each non-null pointer it calls `sub_14009B550` on the sound manager qword_143CD9B60 when the entry's +16 handle and the manager are both non-null, and then sets the entry's state byte at +36 to 4.
- V: appends a 24-byte node at the tail of the entry list whose sentinel is `obj + 280` (count at `obj + 288`; the node is allocated through the vtable of the allocator at `obj + 272`). The node's +16 is the new resource. It then stores the resource in the channel slot `obj + 8 * channel + 480`.
- V: returns 0 on every path. A null allocation or a null constructor result leaves the object unchanged.
- V: the formatted stack path is passed to GameSoundResource_Construct in rdx (its decompiler prototype omits the hidden register arguments); r8d = channel and r9d = 0 (the bank's single sound id). GameSoundResource_Construct passes them on to GameSoundResource_OpenBank, which stores the channel at +24 and sound id at +28, opens the .sab with Resource_FindOrOpen and runs GameSoundResource_Step.
- V: the channel slot is the second of five 23-pointer channel layers at obj + 296 + 184*k: layer 1 is obj+480, so channel 8 is obj+544 and channel 9 is obj+552. GameSoundManager_ClearChannel clears all five layers for that channel before the new resource is stored.
- V: the hash table tested before loading is the track-to-jingle map built by JingleMap_Build; a hit calls Jingle_Play(obj+1384, node+20) instead of loading a music file.
- V: the `track` argument is the 0-based file index (path sound/music/music_%05d.sab); the JingleMap lookup key is track+1 = the 1-based music id in SoundEnhanced Unknown10. Event opcode 0x84 calls this with channel 9 and operand_byte+44; the only stock use is event093.e operand 2 -> track 46 = music_00046.sab.

## State touched

- Calls: [Jingle_Play](Jingle_Play.md), [GameSoundResource_Release](GameSoundResource_Release.md), [Str_Format](Str_Format.md), [Mem_Alloc](Mem_Alloc.md), [GameSoundResource_Construct](GameSoundResource_Construct.md), [GameSoundResource_OpenBank](GameSoundResource_OpenBank.md), [GameSoundManager_ClearChannel](GameSoundManager_ClearChannel.md)

## Referenced by

- Called by: [sub_1402BAB78](sub_1402BAB78.md)
- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md), [MusicIdTravelsAsAByteInTheScriptPathAndAsADwordInTheTransitionPath](../behaviors/MusicIdTravelsAsAByteInTheScriptPathAndAsADwordInTheTransitionPath.md), [MusicTrackFilesAreOpenedByNameThroughTheFileManager](../behaviors/MusicTrackFilesAreOpenedByNameThroughTheFileManager.md), [MusicTrackIndex](../behaviors/MusicTrackIndex.md), [SoundBankPlaybackLayers](../behaviors/SoundBankPlaybackLayers.md)
- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

The hash table at obj+1432 is only read here; JingleMap_Build fills it.

## Open questions

What channel 9 means in the sound object beyond being the music channel opcode 0x84 uses.
