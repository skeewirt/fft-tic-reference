# StatusScreen_ShowStatDeltas

- **Address:** `0x140124A8C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void StatusScreen_ShowStatDeltas(void *screen, void *summary)`
- **Callers:** sub_1400ED124, sub_140115148
- **Callees:** EquipDetailParam_SetNode, sub_14029366C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows, for the 15 stats, how much a previewed change moves them.

## Behavior

- V: for 15 stats: value = summary dword (a3[5..19]) + the screen's base dword (+7284.. = a1[1821..1835]); the sign class (0 / 1 / 2) goes to EquipDetailParam_SetNode with stat rows 6..20.
- V: reached through sub_1400ED124, used after sub_1402C1628 in the equipment and job-change previews.

## State touched

- Calls: [EquipDetailParam_SetNode](EquipDetailParam_SetNode.md)

## Open questions

None recorded.
