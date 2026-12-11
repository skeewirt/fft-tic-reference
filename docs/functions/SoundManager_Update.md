# SoundManager_Update

- **Address:** `0x1401D6988`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SoundManager_Update(void *soundManager, void *timer)`
- **Callers:** sub_1400B57FC (0x1400B5829)
- **Callees:** MusicSlot_FetchRecord, EventSound_SetStateParameter, GameSoundResource_Step, GlobalWork_GetFastForwardMode, SeadEvent_Switch, UnitVoiceEntry_Update, NxdRegistry_Find, NxdTable_GetRowById, NxdEntry_GetRow, sub_1401D8C74

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The sound manager's per-frame update: advances the voice list and the two music transition countdowns.

## Behavior

- V: walks the voice list at +1264 (entries with a vtable at +0x10 and a float at +0x20) before anything else.
- V: transition list: when the oldest node's armed byte (node +0x18) is set, its seconds value (node +0x14, the BGMTransition column hold_seconds) is decreased by frames x step / 300000.0 (0x1401D6C0C..0x1401D6C33); at zero it is cleared, the armed byte is cleared (0x1401D6C3E) and MusicSlot_FetchRecord is called with slot 1 and sound id 127 (0x1401D6C4E, 0x1401D6C55).
- V: restore timer: when the byte +0x550 is set, the float +0x548 (the BGMTransition column restore_seconds) is decreased the same way (0x1401D6C63..0x1401D6C8D); at zero it is cleared, +0x550 is cleared (0x1401D6C9E) and MusicSlot_FetchRecord is called with the saved slot (+0x558) and saved sound id (+0x55C) (0x1401D6CBD).
- V: the same expression, (integer step count at timer +8) x (double at timer +32) / 300000.0, advances the pause manager's and the UI fade's timers in sub_1400B57FC, so both countdown columns are durations in the game's own seconds.

## State touched

- Calls: [MusicSlot_FetchRecord](MusicSlot_FetchRecord.md), [EventSound_SetStateParameter](EventSound_SetStateParameter.md), [GameSoundResource_Step](GameSoundResource_Step.md), [GlobalWork_GetFastForwardMode](GlobalWork_GetFastForwardMode.md), [SeadEvent_Switch](SeadEvent_Switch.md), [UnitVoiceEntry_Update](UnitVoiceEntry_Update.md), [NxdRegistry_Find](NxdRegistry_Find.md), [NxdTable_GetRowById](NxdTable_GetRowById.md), [NxdEntry_GetRow](NxdEntry_GetRow.md)
- Reads: [g_SoundManager](../globals/g_SoundManager.md)
- Writes: [g_SoundManager](../globals/g_SoundManager.md)

## Referenced by

- Observed behaviours: [MusicTransitionRowsAreTwoSecondsCountdowns](../behaviors/MusicTransitionRowsAreTwoSecondsCountdowns.md)

## Notes

Name is ours (IDB: sub_1401D6988). Only the transition parts are described here; the voice list and the sound resource steps are read in the sheets of their own callees.

## Open questions

? what sound id 127 is (nothing in the executable names it); ? the exact class of the timer object (+8 an integer step count, +32 a double).
