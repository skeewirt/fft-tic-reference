# UnitFlytext_HideLabels

- **Address:** `0x14014B47C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitFlytext_HideLabels(void *window, int slot)`
- **Callers:** sub_14013F40C, sub_14014AF04, sub_14014B4B8, sub_14014B87C (2 sites), sub_14014BFFC, sub_14014C224
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Hides the eight labels a unit has for damage numbers and the like.

## Behavior

- V: the unit's set is window + 0x30 + 144 x slot; for each of the eight layout parts from +0x10 of the set that exists it clears the part's visible byte (+0x1A0).
- V: sets the window's label speed (+0xC00) back to 1.0.
- V: the slot is not tested.

## Notes

Source: exe code read 2026-12-26. 60 bytes, read whole; a small function without an entry in the exe's unwind table.

## Open questions

None recorded.
