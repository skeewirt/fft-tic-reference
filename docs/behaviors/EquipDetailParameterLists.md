# EquipDetailParameterLists

- **Kind:** observed behaviour
- **Scope:** engine (UIUnitStatusNumParam, UIEquipDetailNumParam)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [EquipDetail_Refresh](../functions/EquipDetail_Refresh.md), [UnitCard_ShowChangedParams](../functions/UnitCard_ShowChangedParams.md), [EquipDetailParam_SetNode](../functions/EquipDetailParam_SetNode.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the equipment detail parameter rows (table 198) reach the two status parameter tables (197) and the screen.

## Behavior

- V: EquipDetail_Refresh reads the rows (kind, i) of table 198 for i = 0, 1: the row's reference (+0x4) is a key of table 197; the text 197 +0x8 with the value argument goes into the node at +472 + 8 i and the icon node at +504 + 8 i gets +248 = the 197 row's icon_part (+0x4).
- V: the unit card of the equipment preview does the same per changed parameter and colours the board 'Red' or 'Blue' by the sign and shows or hides the percent sign by 197 byte +0xC.

## Open questions

None recorded.
