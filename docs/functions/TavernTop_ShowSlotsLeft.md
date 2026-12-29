# TavernTop_ShowSlotsLeft

- **Address:** `0x14019F8F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long TavernTop_ShowSlotsLeft(void *page, int picked)`
- **Callers:** TavernMenu_OnCommand, TavernTop_OnStateChange
- **Callees:** sub_1400FE9D0, sub_1402AC3F0

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the header's "Who will you send?" with the number of units that can still be picked.

## Behavior

- V: the text is row 1843 of nxd.UI, its number 3 - `picked`; it goes into the header's third place (MainTab at page +608, index 2).

## Referenced by

- Called by: [TavernTop_OnStateChange](TavernTop_OnStateChange.md)

## Notes

Was sub_14019F8F4.

## Open questions

None recorded.
