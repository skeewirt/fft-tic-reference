# SaveRecord_FindEmpty

- **Address:** `0x1402751D0`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `int SaveRecord_FindEmpty(int guest, uint8_t *out)`
- **Callers:** Party_LendCharacterToGuestRecord, UnitWork_StoreToSaveSlot, sub_1402C83C0
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds an empty save record.

## Behavior

- V: returns the first empty record (byte +1 = 0xFF) of 0..49, or of 50..53 when the first argument is not 0; -1 when there is none.
- V: writes 0 to the second argument.

## Open questions

None recorded.
