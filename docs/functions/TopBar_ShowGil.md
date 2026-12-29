# TopBar_ShowGil

- **Address:** `0x1400EC5F4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `long TopBar_ShowGil(void *unused, int amount)`
- **Callers:** ClassicMenu_RunScreenStack, ErrandUnitPick_Input, PoachersDen_OnCommand, Poach_GiveResult, sub_14036B71C, sub_140370EDC
- **Callees:** FormatArgs_Push, TextSlot_Apply

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the party's gil at the top right of the screen.

## Behavior

- V: does nothing while the top bar's agent (agents array +96) is not active or has no page (+72).
- V: the amount becomes the one argument of the text slot at page +64 (its arguments at +128, emptied first), then TextSlot_Apply draws it.

## State touched

- Calls: [FormatArgs_Push](FormatArgs_Push.md), [TextSlot_Apply](TextSlot_Apply.md)

## Referenced by

- Called by: [Poach_GiveResult](Poach_GiveResult.md)

## Notes

Was sub_1400EC5F4.

## Open questions

None recorded.
