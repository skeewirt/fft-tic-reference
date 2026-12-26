# MenusRememberTheUnitTheyWereFilledForInSignedBytes

- **Kind:** observed behaviour
- **Scope:** engine (menus)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [UnitWork_BuildForSlot](../functions/UnitWork_BuildForSlot.md), [g_PartyUnits](../globals/g_PartyUnits.md), [g_PartyCount](../globals/g_PartyCount.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Six bytes keep the place of the unit a job or equipment screen was last filled for. Five are read with sign, so they can tell apart the places 0 to 127 of the unit list.

## Behavior

- V: the bytes are at 0x140906AA3, 0x140906AA4, 0x140906AA5, 0x140906AB0, 0x140906AB1 and 0x143D1AE06.
- V: with a place of 128 or more the comparison never holds: such a screen would be filled again on every frame.
- V: the menus' unit list is g_PartyUnits, a pointer a unit; its length is the byte g_PartyCount. Entry 54 is the scratch unit of a job or equipment preview. Two list screens (sub_1402BF2D0, sub_1402BF488) keep a cursor place for each of 54 units on their stacks and walk g_PartyCount.

## Open questions

None recorded.
