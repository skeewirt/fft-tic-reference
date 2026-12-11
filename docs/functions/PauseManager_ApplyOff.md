# PauseManager_ApplyOff

- **Address:** `0x1400B47B4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PauseManager_ApplyOff(PauseManager *mgr, uint8_t pauseId)`
- **Callers:** PauseManager_Push, PauseManager_Pop
- **Callees:** PauseManager_SetControl, sub_1401D6F9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Switches a pause off: clears the eight controls and stops the row's sound.

## Behavior

- V: calls PauseManager_SetControl(index, id, 0) for index 0..7.
- V: fetches the Pause row; when +8 (sead_event) is non-zero it stops that sound (sub_1401D6F9C(g_SoundManager, id, 0)).

## State touched

- Calls: [PauseManager_SetControl](PauseManager_SetControl.md)
- Reads: [g_SoundManager](../globals/g_SoundManager.md)

## Open questions

None recorded.
