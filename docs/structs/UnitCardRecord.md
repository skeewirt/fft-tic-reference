# UnitCardRecord

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 328 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One unit's card on the menus' unit lists (made by sub_140115024). Only some of its fields were read: those that name the unit, light it, and tell its state in a battle.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by |
|---|---|---|---|---|---|
| <a id="name"></a>`0x5C` | name | `char[64]` | V | The unit's name. |  |
| <a id="list_place"></a>`0xB4` | list_place | `uint8` | V | The unit's place in the menus' list. |  |
| <a id="unused_ba"></a>`0xBA` | unused_ba | `uint8[2]` | V | Not used. |  |
| <a id="state"></a>`0xB5` | state | `uint8` | V | 4: the unit is away; 2 and 3: two other states that mark the card. |  |
| <a id="days_left"></a>`0xB6` | days_left | `uint8` | V | Days until a unit that is away comes back. |  |
| <a id="combat_set"></a>`0xB8` | combat_set | `uint8` | V | The combat set shown as a badge. |  |
| <a id="drawing_slot"></a>`0xBC` | drawing_slot | `uint32` | V | The drawing slot of its figure: the same number as the place. The figure's sprite record starts here. |  |
| <a id="figure_flags"></a>`0xC8` | figure_flags | `uint32` | V | The figure's flags; 8 and 2 move its light cell. |  |
| <a id="cell_state"></a>`0xB5` | cell_state | `uint8` | V | How the place stands in the roster: 1 empty, 2 an egg (bit 0x04 of the menu record's +112), 3 cannot be picked (drawn as any other), 4 away (menu record +359; the plate UI text 439 with the days). RosterCell_RefreshUnit and UnitCard_ShowChangedParams. |  |
| <a id="errand_days"></a>`0xB6` | errand_days | `uint8` | V | The days its errand still takes (days - days gone); 0xFF when no errand names the unit: with state 4 the roster then shows -1. |  |
| <a id="light_column"></a>`0xD8` | light_column | `int8` | V | The column of the light sheet's cell: place % 5. |  |
| <a id="light_row"></a>`0xD9` | light_row | `int8` | V | Its row: place / 5. |  |
| <a id="status_icons"></a>`0xFC` | status_icons | `uint8[40]` | V | The statuses to show, in display order (UnitCard_FillBattleValues). | [UnitCard_FillBattleValues](../functions/UnitCard_FillBattleValues.md) |
| <a id="status_icon_count"></a>`0x124` | status_icon_count | `uint32` | V | Their number. |  |
| <a id="statuses"></a>`0x128` | statuses | `uint8[5]` | V | The unit's status bytes. |  |
| <a id="status_timers"></a>`0x130` | status_timers | `uint8[16]` | V | The statuses' timers. |  |
| <a id="unit_flags"></a>`0x140` | unit_flags | `uint32` | V | The battle record's flag word +0x1F8. |  |
| <a id="control_kind"></a>`0x144` | control_kind | `uint8` | V | 0 the player's unit, 1 the other side's, 2 a guest, 3 under an Auto-battle order; 0xFF outside a battle (BattleUnit_GetControlKind). | [UnitCard_FillBattleValues](../functions/UnitCard_FillBattleValues.md) |

## Behavior

- V: RosterCell_RefreshUnit makes it and RosterList_StoreCell takes it into the list.
- V: on the roster the button of the errand page (input action 0x90) is read only for a cell in state 4; in the states 1 to 3 the button there does nothing.

## Referenced by

- Observed behaviours: [MenuFiguresAreLitByTheirPlaceInTheList](../behaviors/MenuFiguresAreLitByTheirPlaceInTheList.md)

## Open questions

? the other fields.
