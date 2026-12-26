# UnitTag_LightOff

- **Address:** `0x1401018E0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitTag_LightOff(void *holder, int slot)`
- **Callers:** sub_140101370, sub_1401EAD60
- **Callees:** GUINode_StopState, GUINode_ApplyStateAtFrame

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts out the light of a unit's tag on the field.

## Behavior

- V: takes the battle's main window from holder +0x40 and the tag's component from +0x118 + 1,000 x slot; with either missing it does nothing.
- V: stops the lit state (+0xE528) and puts the component at the last frame of the state at +0xE538.
- V: the slot is not tested.

## State touched

- Calls: [GUINode_StopState](GUINode_StopState.md), [GUINode_ApplyStateAtFrame](GUINode_ApplyStateAtFrame.md)

## Notes

Source: exe code read 2026-12-26. 87 bytes, read whole.

## Open questions

None recorded.
