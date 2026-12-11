# PauseManager_ApplyOn

- **Address:** `0x1400B4968`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PauseManager_ApplyOn(PauseManager *mgr, uint8_t pauseId, ...)`
- **Callers:** PauseManager_Push, PauseManager_Pop
- **Callees:** PauseManager_SetControl, sub_1401D6F9C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Switches a pause on: plays the row's sound and applies its eight control bytes.

## Behavior

- V: fetches the Pause row (282); when +8 (sead_event) is non-zero it starts that sound through the sound manager (sub_1401D6F9C(g_SoundManager, id, 1)).
- V: reads the eight bytes +0x10..+0x17 (control_0..control_7) and passes each as the value of PauseManager_SetControl(index 0..7); the loads are at 0x1400B4B62 (+0x10) down to 0x1400B4A87 (+0x17), each in its own switch case.

## State touched

- Calls: [PauseManager_SetControl](PauseManager_SetControl.md)
- Reads: [g_SoundManager](../globals/g_SoundManager.md)

## Notes

The +0x0C string of the Pause row is read by no code.

## Open questions

None recorded.
