# UnitCard_ShowChangedParams

- **Address:** `0x14011C940`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitCard_ShowChangedParams(void *card, ...)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the unit card of the equipment preview with the parameters that change.

## Behavior

- V: lines 734..847: per changed parameter the 'TextBoardParameter%02d' board: 'Red' or 'Blue' by the sign of the change, 'Title' = the UIEquipDetailNumParam row's text +0x8 with the value, 'Icon' +248 = the UIUnitStatusNumParam row's icon_part (+0x4), 'ShowPercent' or 'HidePercent' by that row's percent byte (+0xC).

## Referenced by

- Observed behaviours: [EquipDetailParameterLists](../behaviors/EquipDetailParameterLists.md)

## Notes

Name is ours.

## Open questions

None recorded.
