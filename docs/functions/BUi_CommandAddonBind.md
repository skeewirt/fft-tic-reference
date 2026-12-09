# BUi_CommandAddonBind

- **Address:** `0x140153260`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t BUi_CommandAddonBind(void *addon)`
- **Callers:** (the addon's vtable)
- **Callees:** GUIWidget_FindFirstKind1Component2, GUINode_FindDescendant, GUINode_FindPartByName, UIName_Key, UIName_ReleaseKey, sub_1400F6148, sub_14029F0D4, sub_14028F630, TextSlot_Apply, UIRadioButtonMenu_BindByNames, BUi_CommandAddonReset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds the command addon to its layout (ffto_battle_command.uib): the action list, the Abilities menu, the Chocobo menu and the six main menu pages.

## Behavior

- V: stores the descendants ActionList (+72), ActionMenu (+80), ChocoboMenu (+88) and BattleMenu01..06 (+96..+136) of the widget's component.
- V: ActionList's ListAction (kind 9) gets the addon's id as an owner; ActionMenu's TextTitle gets text 3802 and its rows are bound to the radio menu at +1144 with UIRadioButtonMenu_BindByNames (the name table at 0x14070FD10: RadioButton01..04, count 4); ActionList's TextTitle gets 2721.
- V: the widget ids of ActionMenu and ActionList go to g_CharaRenderMgr +44504 / +44508; ends with BUi_CommandAddonReset.
- V: ActionMenu in the layout holds RadioButton01..04 only (rows 49 px apart from y 38) in a LayerRoot of 360 x 288; the frame (NineGrid02) is sized from its parent (flags +140 = 0x0A): a size or a scale set on the frame changed nothing on screen, a size set on LayerRoot (360 x 337) drew the frame one row taller (seen live 2026-12-09).

## State touched

- Calls: [GUIWidget_FindFirstKind1Component2](GUIWidget_FindFirstKind1Component2.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [sub_1400F6148](sub_1400F6148.md), [TextSlot_Apply](TextSlot_Apply.md), [UIRadioButtonMenu_BindByNames](UIRadioButtonMenu_BindByNames.md)

## Open questions

None recorded.
