# PartyUnit_IsGuest

- **Address:** `0x1402C0608`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool PartyUnit_IsGuest(const PartyUnit *unit)`
- **Callers:** RosterCell_RefreshUnit, sub_1402BC720, sub_1402C0D14, sub_1402C0DB8, sub_1402C1EA8, sub_140369AB0
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Whether the menus treat a unit of their list as a guest: one they show apart and do not count among the members.

## Behavior

- V: outside a battle (dwords 0x142FF9F30 and 0x142FF9F34 both 0) a unit is a guest when its save record number (word +44) is 50 or more.
- V: in the menu modes 21, 43, 44 and 51 (word 0x141848BB0) nobody is.
- V: in a battle it is the unit whose word +2 is 2; no unit at all answers no.

## Referenced by

- Called by: [RosterCell_RefreshUnit](RosterCell_RefreshUnit.md)

## Notes

Was sub_1402C0608. Read in the disassembly (2027-01-01).

## Open questions

? which screens the menu modes 21, 43, 44 and 51 are.
