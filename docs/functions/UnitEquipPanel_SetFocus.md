# UnitEquipPanel_SetFocus

- **Address:** `0x140296290`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitEquipPanel_SetFocus(uint8_t *panel, bool on)`
- **Callers:** sub_140123170, UnitEquipPanel_BindRows
- **Callees:** UnitEquipPanel_PlayRowHighlight

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Plays the card's FocusOn or FocusOff state and, when turning on, starts the highlight of the cursor row.

## Behavior

- V: plays FocusOn / FocusOff on the panel's node; turning on it calls UnitEquipPanel_PlayRowHighlight with the row (+2900).

## State touched

- Calls: [UnitEquipPanel_PlayRowHighlight](UnitEquipPanel_PlayRowHighlight.md)

## Notes

Read 2026-12-11.

## Open questions

None recorded.
