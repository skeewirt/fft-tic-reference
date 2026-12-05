# GUIState_AddListener

- **Address:** `0x1400F797C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void GUIState_AddListener(GUIState *state, GUIAddon *addon)`
- **Callers:** ContinuousConfirm_Setup, ContinuousConfirm_PlacePosition
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Registers an addon as a listener of a UI state: stores its id in the first free of the state's four listener slots.

## Behavior

- V: stores the addon id (addon +8) in the first free slot of the state's four listener slots (+60..+72), unless it is already there.
- I: the addon then receives the state's events (the continuous-battle screen's event handler reacts to them).

## Referenced by

- Called by: [ContinuousConfirm_PlacePosition](ContinuousConfirm_PlacePosition.md), [ContinuousConfirm_Setup](ContinuousConfirm_Setup.md)

## Open questions

None recorded.
