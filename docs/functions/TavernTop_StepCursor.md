# TavernTop_StepCursor

- **Address:** `0x14019F438`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TavernTop_StepCursor(void *menu, int step, bool wrap)`
- **Callers:** A table entry at 0x14070C960 (no direct call)
- **Callees:** sub_1402AC7E0, sub_1400F4BCC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Steps the button cursor of the tavern's top page.

## Behavior

- V: menu is the page's part at +48: the cursor is its +548 (page +596), the button count its +552.
- V: the new index is cursor + step, wrapped at both ends when wrap is set, else held within 0..count - 1.
- V: when it differs from the cursor: sub_1402AC7E0(menu + 24, index) focuses the button and sound 17 plays.

## State touched

- Calls: [sub_1400F4BCC](sub_1400F4BCC.md)

## Notes

Was sub_14019F438.

## Open questions

None recorded.
