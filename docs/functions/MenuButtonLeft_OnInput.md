# MenuButtonLeft_OnInput

- **Address:** `0x1402ABED0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void MenuButtonLeft_OnInput(UIGadgetFFTOMenuButtonLeft *g, MenuInputResult *out, uint8 *input)`
- **Callers:** sub_140198E78, sub_1401AD6F8, sub_1401B0A7C
- **Callees:** Input_IsActionMapped, sub_1402AB47C, UIMenuFunction_OnInput, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Input of the left menu buttons: confirm answers the cursor, back answers 100, other input moves the cursor.

## Behavior

- V: confirm (action 26 mapped) or the auto-confirm byte +312: out[0] = the cursor (+404).
- V: back (sub_1402AB47C on the menu interface at +16): out[0] = 100.
- V: otherwise UIMenuFunction_OnInput(g +16, input); the radio menu's index (+304) replaces the cursor when it is 0 or more; a changed cursor sets byte out+8 = 1, out[1] = the cursor and plays SeDefine key 17 (sub_1400F4BCC).

## State touched

- Calls: [UIMenuFunction_OnInput](UIMenuFunction_OnInput.md), [sub_1400F4BCC](sub_1400F4BCC.md)
- Reads: [UIGadgetFFTOMenuButtonLeft](../structs/UIGadgetFFTOMenuButtonLeft.md)
- Writes: [UIGadgetFFTOMenuButtonLeft](../structs/UIGadgetFFTOMenuButtonLeft.md)

## Referenced by

- Called by: [PoachersDen_TopMenuStep](PoachersDen_TopMenuStep.md)

## Open questions

None recorded.
