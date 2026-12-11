# g_GUICore

- **Kind:** global
- **Address:** `0x143CDAA98`
- **Type:** `GUICore *`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The UI core singleton: widget list +24..+32, handler list +56..+64, event queue +80, screen-to-UI layer transforms +216 (144 B each), pointer x/y ints +1880/+1884, hover key +1920, focus key +1968.

## Referenced by

- Read by: [GUIComponentCustom_CursorEnter](../functions/GUIComponentCustom_CursorEnter.md), [GUIComponentList_LayoutSlots](../functions/GUIComponentList_LayoutSlots.md), [GUIComponent_CursorLeave](../functions/GUIComponent_CursorLeave.md), [GUICore_FocusNode](../functions/GUICore_FocusNode.md), [GUICore_OnInputState](../functions/GUICore_OnInputState.md), [GUICore_UpdateFrame](../functions/GUICore_UpdateFrame.md), [GUICursorHand_GetTargetPoint](../functions/GUICursorHand_GetTargetPoint.md), [GUICursorHand_Update](../functions/GUICursorHand_Update.md), [GUICursor_UpdateIndex](../functions/GUICursor_UpdateIndex.md), [GUIInput_IsPointerOverLayer](../functions/GUIInput_IsPointerOverLayer.md), [GUILayer_BuildRecord](../functions/GUILayer_BuildRecord.md), [GUIMessageHandler_Dispatch](../functions/GUIMessageHandler_Dispatch.md), [GUITextNode_SetString](../functions/GUITextNode_SetString.md), [GUITextNode_UpdateLayout](../functions/GUITextNode_UpdateLayout.md), [GUIWidget_Tick](../functions/GUIWidget_Tick.md), [Input_ListenerBroadcast](../functions/Input_ListenerBroadcast.md), [UIGadgetFFTOVScrollText_HandleScrollInput](../functions/UIGadgetFFTOVScrollText_HandleScrollInput.md), [sub_1401D1E30](../functions/sub_1401D1E30.md), [sub_1401D1EAC](../functions/sub_1401D1EAC.md), [sub_1401D2E9C](../functions/sub_1401D2E9C.md)
- Written by: [GUISystem_CreateSingletons](../functions/GUISystem_CreateSingletons.md), [PauseManager_SetControl](../functions/PauseManager_SetControl.md)

## Open questions

None recorded.
