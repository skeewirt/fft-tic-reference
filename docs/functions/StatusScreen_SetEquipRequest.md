# StatusScreen_SetEquipRequest

- **Address:** `0x1401247E0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_SetEquipRequest(uint8_t *addon, const uint8_t *request, bool keep)`
- **Callers:** sub_1401158E4, sub_140115DBC, sub_1402C19EC
- **Callees:** UnitEquipPanel_Refresh

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Gives the Status screen's Equip & Abilities card a new request: keeps a copy in the addon and refreshes the card from it.

## Behavior

- V: with `keep` set it copies the 704-byte request to addon +7364 (the copy StatusPanel_ShowSlotDetail and StatusScreen_EquipGuideKind read: its ability ids at +7364 + 252 + 64 + 88 * k).
- V: then, unless the byte addon +8151 is set, UnitEquipPanel_Refresh(addon + 968, request).

## State touched

- Calls: [UnitEquipPanel_Refresh](UnitEquipPanel_Refresh.md)

## Notes

Read whole (2026-12-12). sub_1402C19EC builds the request with sub_1402C185C first.

## Open questions

? what addon +8151 holds.
