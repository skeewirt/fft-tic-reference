# GameSoundManager_InitBanks

- **Address:** `0x1401D6600`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundManager_InitBanks(GameSoundManager *manager_plus_8)`
- **Callers:** secondary interface vtable slot 1 (0x1407133F8)
- **Callees:** sub_140037CA4, Resource_FindOrOpen, EventSound_SetStateParameter, BattleSound_SetStateParameter

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Loads the two permanent common banks, sets the initial event/battle sound states and makes the manager the owner of the jingle player.

## Behavior

- V: this is the secondary-interface vtable slot 1; rcx is the manager's +8 interface pointer, so rcx[151] is manager+1216 and rcx[156] is manager+1256.
- V: Resource_FindOrOpen loads sound/common/sound.sab into manager+1216 and sound/common/sound_enhanced_ui.sab into manager+1256.
- V: calls EventSound_SetStateParameter(manager, 0) and BattleSound_SetStateParameter(manager, 20).
- V: stores manager base (rcx-8) at manager+1384, the owner pointer of the embedded jingle/event-sound player.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md), [EventSound_SetStateParameter](EventSound_SetStateParameter.md), [BattleSound_SetStateParameter](BattleSound_SetStateParameter.md)

## Referenced by

- Reads file formats: [SoundBankSab](../formats/SoundBankSab.md)

## Notes

The two bank handles are the permanent common/UI banks; music, movie and novel banks are opened per GameSoundResource.

## Open questions

None recorded.
