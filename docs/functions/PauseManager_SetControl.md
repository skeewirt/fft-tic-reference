# PauseManager_SetControl

- **Address:** `0x1400B4894`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void PauseManager_SetControl(PauseManager *mgr, int index, uint8_t pauseId, uint8_t on)`
- **Callers:** PauseManager_ApplyOn, PauseManager_ApplyOff
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets or clears one of the eight pause controls.

## Behavior

- V: index 1 sets or clears bit (pauseId - 1) of the dword array at g_GUICore +2132 (= +0x854; the code uses the decimal), only for ids 1..15.
- V: index 2 sets or clears bit 2 of the manager's flag dword at +24 and stores the value in dword_140C6B1C8.
- V: every other index sets or clears bit 'index' of the flag dword at +24 (only when it changes).

## State touched

- Writes: [g_GUICore](../globals/g_GUICore.md)

## Referenced by

- Called by: [PauseManager_ApplyOff](PauseManager_ApplyOff.md), [PauseManager_ApplyOn](PauseManager_ApplyOn.md)
- Resolves registries: [PauseControlIndex](../registries/PauseControlIndex.md)

## Notes

Which behaviour each flag bit and the GUICore bit mask switch off is not known.

## Open questions

? the readers of manager +24 bits and of the g_GUICore +2132 mask.
