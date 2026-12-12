# CombatSet_SelectedIndex

- **Address:** `0x1400ED5C0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `char CombatSet_SelectedIndex(void)`
- **Callers:** sub_140336F5C, sub_140337DA0, CombatSet_Save
- **Callees:** -

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The combat set the Status screen's set view has selected (0, 1 or 2).

## Behavior

- V: asks the Status addon (root +16 -> +88) whether it is up (vtable +16); when it is, returns the byte +12832 of its +112 child (0 when that child is null); when it is not, returns that answer (0).

## Referenced by

- Called by: [CombatSet_Save](CombatSet_Save.md)

## Notes

Was sub_1400ED5C0. Read in IDA (2026-12-12).

## Open questions

None recorded.
