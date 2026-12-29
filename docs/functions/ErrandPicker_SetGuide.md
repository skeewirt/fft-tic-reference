# ErrandPicker_SetGuide

- **Address:** `0x14019E1C8`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandPicker_SetGuide(void *screen)`
- **Callers:** TavernMenu_OnCommand, TavernScreen_SetState, ErrandUnitPick_Input
- **Callees:** UIGuide_GetKey, UIGuide_Set

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the footer of the errand's unit grid by what is picked.

## Behavior

- V: `screen` is the tavern screen; it reads the picker page at +128.
- V: the footer guide (nxd.UIButtonGuide) becomes row 5022 with nobody picked, 5023 when the unit under the hand is one of the picked, else 5028; nothing is done when that row is shown already.

## State touched

- Calls: [UIGuide_GetKey](UIGuide_GetKey.md), [UIGuide_Set](UIGuide_Set.md)

## Referenced by

- Called by: [TavernScreen_SetState](TavernScreen_SetState.md)

## Notes

Was sub_14019E1C8.

## Open questions

None recorded.
