# g_InputModule

- **Kind:** global
- **Address:** `0x143CD9EE8`
- **Area:** [Input](../areas/input.md)
- **Type:** `void *`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UI input module: a copy of the device state at +8, 256 action rows of 48 bytes at +1360 (record InputActionRow), the context mask at +13720.

## Referenced by

- Read by: [BattleControl_FrameUpdate](../functions/BattleControl_FrameUpdate.md), [Battle_TimelineFocusCamera](../functions/Battle_TimelineFocusCamera.md), [EventControl_RunningTick](../functions/EventControl_RunningTick.md), [InputGlyph_GetKeyGlyph](../functions/InputGlyph_GetKeyGlyph.md), [InputRows_ApplyKeyBindings](../functions/InputRows_ApplyKeyBindings.md), [InputRows_ApplyPadLayout](../functions/InputRows_ApplyPadLayout.md), [InputRows_Rebuild](../functions/InputRows_Rebuild.md), [Input_RemapBindingsToKeyboardType](../functions/Input_RemapBindingsToKeyboardType.md), [Input_RemapButtonForKeyboardType](../functions/Input_RemapButtonForKeyboardType.md), [UIAddon_ApplyRowToWidget](../functions/UIAddon_ApplyRowToWidget.md), [WorldMap_UpdateFastForward](../functions/WorldMap_UpdateFastForward.md)
- Written by: [InputModule_RefreshKeyboardLayout](../functions/InputModule_RefreshKeyboardLayout.md), [Input_ApplyPadAssignments](../functions/Input_ApplyPadAssignments.md)

## Open questions

None recorded.
