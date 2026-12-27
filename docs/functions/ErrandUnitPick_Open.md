# ErrandUnitPick_Open

- **Address:** `0x14036D084`
- **Area:** [Errands](../areas/errands.md)
- **Prototype:** `void ErrandUnitPick_Open(void)`
- **Callers:** Errand_ConfirmDialogInput (through the jump at 0x14036CB1C)
- **Callees:** TavernScreen_SetState, UIGuide_Show, JobScreen_RefreshAfterChange, sub_1402BC46C, sub_1402C1CEC, sub_1402C1EA8, sub_1402BE694, sub_1402C1098

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the unit picker of an errand.

## Behavior

- V: sets g_SelectedShopIndex to 0, moves the tavern screen to state 6 (TavernScreen_SetState) and rebuilds the unit lists and the unit screen.
- V: pushes classic menu control kind 36 (ErrandUnitPick_Input) and sets byte 0x142FF3CAE, which makes that step drop the pad word once.
- V: the errand is not in g_ErrandRow yet: that record is filled when the units leave (ErrandUnitPick_Input). Until then the chosen errand is the board page's entry under the hand (sub_1401A1D28 on the page at tavern screen +120), its number at entry +312 (seen live 2026-12-27).

## State touched

- Calls: [TavernScreen_SetState](TavernScreen_SetState.md), [UIGuide_Show](UIGuide_Show.md), [JobScreen_RefreshAfterChange](JobScreen_RefreshAfterChange.md)

## Notes

Was sub_14036D084.

## Open questions

None recorded.
