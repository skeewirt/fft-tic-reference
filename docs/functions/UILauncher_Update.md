# UILauncher_Update

- **Address:** `0x1401B8E08`
- **Area:** [Application and startup](../areas/app-startup.md)
- **Prototype:** `void __fastcall UILauncher_Update(UIAgentFFTOLauncher *agent)`
- **Callers:** UIAgentFFTOLauncher_vfunc_1 (0x1401B8DFA)
- **Callees:** SoundManager_StartOrCancelTransition, UIState_BeginTransition, sub_1400FB3B0, ConfirmWindow_SetDialog, ConfirmWindow_ShowHide, UIName_Assign, UILauncher_StartClassic, UILauncher_StartEnhanced, UIGuide_Show, UITable_GetRowByKey, UIAgentFFTOLauncher_Close, Input_PauseFor

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The mode select screen's per-frame step: shows a page once its fade is over, answers the confirm windows, and closes the screen after Start Game.

## Behavior

- V: the step is the byte at agent +73. 2: shows page +80 on the add-on (UIAddonFFTOLauncher_ShowPage), step 3. 3: waits for the window's answer (signed byte +76; -1 = none): 0 starts the mode of button +80 (110 UILauncher_StartEnhanced, 112 UILauncher_StartClassic), more than 0 puts the buttons back and step 0. 4: opens the confirm window of UI text 0xB5, step 5. 5: on answer 0 stops track slot 5, begins fade 6, step 6. 6: at the end of the fade sets the quit byte at g_Application +1520.
- V: step 1 is the way out after Start Game (UILauncher_StartEnhanced sets step 1 and the pending result 1 at +75). While the fade timer at g_UIStateFade +16 is above 0 it holds input for 0.1 s and returns.
- V: then it waits for the confirm sound: it takes row (0x45, 0x101) with UITable_GetRowByKey, and when the row's word +8 is 350 it walks the list at g_SoundManager +280 (each node's +16 leads to a sound whose +32 is its number). While the row's sound (dword +12) is in the list, it holds input for 0.1 s and returns. Only then it closes the screen (UIAgentFFTOLauncher_Close) and writes the result to +74, which Boot_Update reads.
- V (seen live 2026-12-23): on a PC whose sound output did not run (after standby) sound 0x87 stayed in the list, and the game sat on a black screen with the loading wheel after Start Game, at every launch. With the row's word +8 set to 0 it went on to the title at once.

## State touched

- Calls: [SoundManager_StartOrCancelTransition](SoundManager_StartOrCancelTransition.md), [UIState_BeginTransition](UIState_BeginTransition.md), [ConfirmWindow_SetDialog](ConfirmWindow_SetDialog.md), [ConfirmWindow_ShowHide](ConfirmWindow_ShowHide.md), [UIName_Assign](UIName_Assign.md), [UIGuide_Show](UIGuide_Show.md), [UITable_GetRowByKey](UITable_GetRowByKey.md), [Input_PauseFor](Input_PauseFor.md)
- Reads: [g_UIStateFade](../globals/g_UIStateFade.md), [g_SoundManager](../globals/g_SoundManager.md)
- Writes: [g_Application](../globals/g_Application.md)

## Notes

Whole function read.

## Open questions

None recorded.
