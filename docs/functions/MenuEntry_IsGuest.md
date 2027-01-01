# MenuEntry_IsGuest

- **Address:** `0x1402C064C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool MenuEntry_IsGuest(const uint8_t *entry)`
- **Callers:** sub_1402C1310, sub_1402C1628
- **Callees:** sub_14036099C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The test of PartyUnit_IsGuest for an entry of a menu that names its unit by the save record's number at +10.

## Behavior

- V: outside a battle: word entry +10 is 50 or more, and never in the menu modes 21, 43, 44 and 51.
- V: in a battle: sub_14036099C answers 1.

## State touched

- Calls: [sub_14036099C](sub_14036099C.md)

## Referenced by

- Called by: [sub_1402C1310](sub_1402C1310.md), [sub_1402C1628](sub_1402C1628.md)

## Notes

Was sub_1402C064C. Read in the disassembly (2027-01-01).

## Open questions

None recorded.
