# StatusScreen_EquipGuideKind

- **Address:** `0x140125C04`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool StatusScreen_EquipGuideKind(uint8_t *addon)`
- **Callers:** StatusScreen_EquipInput, sub_1401158E4
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Tells the footer guide whether the card's cursor is on the job command or second command row holding a command.

## Behavior

- V: true when the row (addon +3868) is 5 or 6 and the request copy's ability entry for it (addon +7680 + 88 * (row - 5)) is set with a value above 0.

## Referenced by

- Called by: [StatusScreen_EquipInput](StatusScreen_EquipInput.md)

## Notes

Read 2026-12-11.

## Open questions

None recorded.
