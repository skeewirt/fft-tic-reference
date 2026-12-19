# Menu_StepRowFromInput

- **Address:** `0x14022BC78`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Menu_StepRowFromInput(void *menu, int *row)`
- **Callers:** sub_14022CBE4 (the battle command menu's loop), sub_14022C5E0
- **Callees:** Menu_StepRow

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

One frame of a battle menu's up / down: reads the two directions and steps the row through Menu_StepRow.

## Behavior

- V (read 2026-12-19): when sub_14022B9F4 allows input, the up action (mask 0x1000, action 0xA4) gives -1 and down (0x4000, 0xA5) +1 (both: 0); the wrap flag is Input_TestAction's answer for the pressed one (a held key stops at the ends, a fresh press wraps: I from the call, not seen); the result is written back to *row.

## State touched

- Calls: [Menu_StepRow](Menu_StepRow.md)

## Open questions

None recorded.
