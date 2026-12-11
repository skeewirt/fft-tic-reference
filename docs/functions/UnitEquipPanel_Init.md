# UnitEquipPanel_Init

- **Address:** `0x140294824`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitEquipPanel_Init(uint8_t *panel)`
- **Callers:** sub_140121680, sub_14012775C, sub_14012AA3C, sub_14019AA3C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructs the Equip & Abilities card's panel object: clears the cursor row, the hand-layout byte and the radio-button menu.

## Behavior

- V: writes the row (+2900) and the hand-layout byte (+2901) to 0 and constructs the radio-button menu at +1744 (its hovered index at +2024).

## Notes

Read 2026-12-11. Several screens build the panel (the Status screen, and the other callers: which screens they are is not settled).

## Open questions

? which screen each caller builds.
