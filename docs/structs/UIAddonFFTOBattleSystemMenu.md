# UIAddonFFTOBattleSystemMenu

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The battle's System Menu (ffto_battle_system_menu_02.uib): the rows Units, Retry, Load, Settings, Return to World Map and Return to Title Screen, and the line of help below them. Reached from UIAgentFFTOBattleSystemMenu +64. Only the members below are known.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="vtable"></a>+0x0 | vtable | `void*` | V | 0x140712CA0. |
| <a id="radio_menu"></a>+0x30 | radio_menu | `object` | V | +48: the menu of the rows. Its count is at the addon's +64 (6), its row nodes from +72, 8 bytes each, in the order 0 Units, 1 Retry, 2 Load, 3 Settings, 4 Return to World Map, 5 Return to Title Screen (UIRadioButtonMenu_BindByNames). |
| <a id="pointed_row"></a>+0x148 | pointed_row | `int32` | V | +328: the row under the mouse; seen live 2026-12-31: it also follows the hand when the hand is moved with the keys. |
| <a id="pressed"></a>+0x150 | pressed | `uint8` | I | +336: 1 on the frame a row is clicked. |
| <a id="pending_press"></a>+0x151 | pending_press | `uint8` | V | +337: a click on the row at +328 that waits for the next step; seen live 2026-12-31: 1 written here with +328 = 2 opened the Load list. |
| <a id="help_text"></a>+0x4D0 | help_text | `GUINode*` | V | +1232: the component of the help line; its part Text holds the caption's UI text row. |
| <a id="shown_row"></a>+0x530 | shown_row | `int32` | V | +1328: the row drawn as selected. |
| <a id="open"></a>+0x540 | open | `uint8` | V | +1344: 1 while the menu is up. |
| <a id="leaving"></a>+0x541 | leaving | `uint8` | V | +1345: not 0 once a row has been taken and the menu closes. |

## Behavior

- V: the row the hand is on is kept outside the addon, in the byte at g_CharaRenderMgr +11408, and the menu's page in the byte at +13495 (0 the rows, else a question such as Retry's).
- V (seen live 2026-12-31): a row number of 6 left in +11408 puts the hand on row 0 when the menu opens again.
- V (the layout, seen live 2026-12-31): the layout has a seventh button, ButtonText07, that the game never binds. Its part in the layout is hidden (visible byte +144 = 0); bound with UIRadioButtonMenu_BindByNames and made visible it draws and takes the hand as the other six do.
- V (seen live 2026-12-31): a button's height is the i32 at +60 of its part in the layout (GUINode_FindPartByName), with +149 = 1 to have it placed again. The node the radio menu holds is another object, the button's own component: a position written there moves its pieces inside the button and the row draws as a black box.

## Open questions

? the size of the object; ? the members between the ones listed.
