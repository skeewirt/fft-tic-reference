# StatusScreen_CopyEquipRequest

- **Address:** `0x140115320`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *StatusScreen_CopyEquipRequest(uint8_t *module, uint8_t *out)`
- **Callers:** StatusPanel_ShowSlotDetail, sub_140197BCC
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Copies the Status screen's kept card request (704 bytes) out of its addon.

## Behavior

- V: the addon is module +80; when it is set, its 704 bytes at +7364 go to `out` (the request StatusScreen_SetEquipRequest kept).

## Notes

Read whole (2026-12-12). StatusPanel_ShowSlotDetail takes the ability id of card row r from this copy (entry r - 5, id at +64).

## Open questions

None recorded.
