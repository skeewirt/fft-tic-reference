# ListIndex_StepByInput

- **Address:** `0x1400F6E50`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int ListIndex_StepByInput(int index, int first, int last, int columns, unsigned int a5, int a6, char wrap_keys)`
- **Callers:** JobChangeAddon_StepAbilityView, UIListGadget_ClassicInput, sub_1402ADF18, sub_1402B5AE8, sub_140321DB8, sub_140362468, sub_14037D1DC
- **Callees:** sub_1400F6FA0, sub_1400F704C, sub_1400F52C8, Input_TestAction

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The next index of a grid list for the directions pressed now.

## Behavior

- V: 0 when index, first or last is negative. The horizontal and vertical steps come from sub_1400F6FA0 / sub_1400F704C (a5, a6); with a step, sub_1400F52C8(index, dx, dy, first, last, columns, wrap) gives the index (0 when it is negative).
- V: with no step and wrap_keys set, Input_TestAction(a5, 8, 41) moves to index + 1 (0 past last) and Input_TestAction(a5, 4, 42) to index - 1 (last below 0).

## State touched

- Calls: [sub_1400F6FA0](sub_1400F6FA0.md), [sub_1400F704C](sub_1400F704C.md), [Input_TestAction](Input_TestAction.md)

## Referenced by

- Called by: [JobChangeAddon_StepAbilityView](JobChangeAddon_StepAbilityView.md), [UIListGadget_ClassicInput](UIListGadget_ClassicInput.md)

## Notes

Name is ours (was sub_1400F6E50).

## Open questions

What a5 and a6 select in the input module.
