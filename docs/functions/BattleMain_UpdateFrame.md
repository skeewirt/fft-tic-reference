# BattleMain_UpdateFrame

- **Address:** `0x1401069B4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void BattleMain_UpdateFrame(void *addon)`
- **Callers:** vtable of UIAddonFFTOBattleMain4 (method 14)
- **Callees:** UnitInfoPanel_Fill, GUINode_FindPartByName, TurnPanel_CycleStatusIcons, UIName_Key, UIName_ReleaseKey, sub_1400F5828, sub_14010A550, sub_14010A858, TurnRow_Refresh, sub_14010C624

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The battle screen's work of every frame: fills the unit panel of a side whose figures changed and refreshes the marks over the units and the turn bar.

## Behavior

- V: method 14 of the class UIAddonFFTOBattleMain4 (its run-time type name is in the exe). It returns at once while the component pointers at +48 and after are not resolved.
- V: for side 0 and 1: when the byte at +66673 + side is set, UnitInfoPanel_Fill is called with the panel at +60728 + 2368 * side and the view at +65464 + 212 * side, and the byte is cleared.
- V (seen live 2026-12-21): the turn bar's node is shown (GUINode +144 = 1) through the whole fight, on enemy turns and while a facing is chosen too, and not while units are placed or the opening scene plays.
- V: the component pointers (+48 map info, +56 attack preview, +64 the right unit panel, +72 the left one, +80 turn bar, +88 survey text) are looked up by name in the class's method 4 (the function at 0x14010559C, another method).

## State touched

- Calls: [UnitInfoPanel_Fill](UnitInfoPanel_Fill.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [TurnPanel_CycleStatusIcons](TurnPanel_CycleStatusIcons.md), [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [TurnRow_Refresh](TurnRow_Refresh.md)

## Open questions

? sub_14010A550 and sub_14010A858 (run after the panel's fill).
