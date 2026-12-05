# ContinuousConfirm_SetMapTitle

- **Address:** `0x140148DE4`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ContinuousConfirm_SetMapTitle(unsigned int key, int choice)`
- **Callers:** sub_1401EF0D8
- **Callees:** MapTitleLabel_SetText, PlaceName_GetText

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the battle map title label from the ContinuousSortieConfirm row: two place names under text 3924.

## Behavior

- V: MapTitleLabel_SetText(label, 3924, [PlaceName(+0x30), PlaceName(+0x60[choice] when the place_names_2 list (+0x60) is not empty, else +0x34)]).

## State touched

- Calls: [MapTitleLabel_SetText](MapTitleLabel_SetText.md), [PlaceName_GetText](PlaceName_GetText.md)
- Reads: [g_ContinuousSortieConfirmTable](../globals/g_ContinuousSortieConfirmTable.md)

## Open questions

None recorded.
