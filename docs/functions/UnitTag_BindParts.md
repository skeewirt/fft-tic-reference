# UnitTag_BindParts

- **Address:** `0x140105230`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UnitTag_BindParts(void *window, int slot, GUIPart *part, GUIComponent *component)`
- **Callers:** UIAddonFFTOBattleMain4_vfunc_4
- **Callees:** UIName_Key, UIName_ReleaseKey, GUINode_FindPartByName, GUINode_FindDescendant, GUINode_SetPosition, sub_140104E14

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds the parts of one unit's tag on the field: finds them by name in the tag's component and notes them in the window's UnitTagBlock.

## Behavior

- V: with the part or the component missing it does nothing. The block is window + 0x110 + 1,000 x slot; the slot is not tested.
- V: writes the part to +0x0 and the component to +0x8, and sets the component's byte +0x231 to 1.
- V: looks for three HP bars, `P_HP`, `E_HP` and `T_HP`, each with its gauge (`Gauge_P_HP_Mini` and so on, a part of kind 12), and hands each pair to sub_140104E14 for the block's places +0x10, +0x148 and +0x280.
- V: `Balloon` goes to +0x3B8 (the part, moved to 86, 34) and +0x3C0 (the component), its `TextBoardBalloon` to +0x3C8, and that one's text `Title` (a part of kind 3) to +0x3D0.

## State touched

- Calls: [UIName_Key](UIName_Key.md), [UIName_ReleaseKey](UIName_ReleaseKey.md), [GUINode_FindPartByName](GUINode_FindPartByName.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_SetPosition](GUINode_SetPosition.md)
- Writes: [UnitTagBlock](../structs/UnitTagBlock.md)

## Notes

Source: exe code read 2026-12-26. 874 bytes, read whole. The code counts from the window's start, so the block's offsets stand in it with 0x110 added.

## Open questions

I: P, E and T stand for the player's side, the enemies and a third kind of unit.
