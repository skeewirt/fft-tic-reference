# GameSoundManager_Construct

- **Address:** `0x1401D61B0`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `__int64 __fastcall GameSoundManager_Construct(GameSoundManager *manager)`
- **Callers:** GameTelemetryManager_Construct (singleton creation)
- **Callees:** memset, sub_140062D58

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructs the game sound manager: installs its vtables, initialises its embedded lists, transition queue, jingle player and the 5 x 23 channel resource table.

## Behavior

- V: the object starts at +0 (GameSoundManager vtable), +8 (secondary interface vtable), +16 dword 0, +152 dword 0 and 0x5C zero bytes from +156: that is the 23-dword per-channel current-sound-id array (+156..+247).
- V: +272..+288 build the allocator and a 24-byte list sentinel for the active GameSoundResource list (count at +288); +280 is the sentinel pointer.
- V: +1264..+1280 initialise the unit-voice list (allocator at +1264, 72-byte node sentinel at +1272, count at +1280); +1288..+1304 the facility-voice list; +1316 is set to 20 and +1328..+1360 the music transition queue (allocator +1328, sentinel +1336, count +1344, restore timer +1352, armed byte +1360); +1376..+1424 prepare the jingle player/hash map; +1424 is initialised with sub_140062D58(manager+1424, 16, ...) and +1456/+1464 hold 7 and 8; +1472..+1496 another list (allocator +1472, sentinel +1480, count +1488, flag +1496).
- V: +24 is a 16-qword pointer array cleared to zero; +296 is cleared for 0x3C0 bytes: the 5 layers of 23 resource pointers (115 qwords = 920 bytes from +296 to +1215) followed by the bank-handle area (+1216..+1255).
- V: initialises +252..+268 from the xmmword at 0x1407239A0 (the five user volume slider values) and stores 1.0 at +1392.

## Referenced by

- Observed behaviours: [GameSoundChannels](../behaviors/GameSoundChannels.md)

## Notes

The 5 x 23 layout is the basis of the game sound channel model; see behavior GameSoundChannels.

## Open questions

None recorded.
