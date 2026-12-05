# ConfirmWindow_BindByName

- **Address:** `0x14029C5D0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void ConfirmWindow_BindByName(UIGadgetFFTOConfirmWindow *w, GUINode *root, const char *name, int a4)`
- **Callers:** UIAddonFFTOConfig_BindNodes, ffto::Game::UI::UIAddonFFTOEvent_vfunc_4, ffto::Game::UI::UIAddonFFTOLauncher_vfunc_4, sub_140120900, sub_140127CEC, sub_14012A1C8, sub_14012D25C, sub_14014CC64, sub_14015EA90, sub_140187EB8, sub_1401951E4, sub_1401954E8, sub_1401A58C0, sub_1401A9AAC, sub_1401ADAE8, sub_1401B5E3C, sub_1401B8B54 and one more screen binder
- **Callees:** UIName_Key, GUINode_FindDescendant, sub_14029C2C4, GUINode_PlayShowHide

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Binds a confirm window to the node of the given name under a screen's root node.

## Behavior

- V: finds the named node under the root and binds the window's nodes from it (sub_14029C2C4: 'ButtonGuide', 'Text' or 'Title', 'Button01'.. with node tag 5 and the option index).
- V: then the window's root (+24) = the screen root, and GUINode_PlayShowHide(root, show = the dark backdrop byte +431, instant 0, 'ShowBlack', 'HideBlack').

## State touched

- Calls: [UIName_Key](UIName_Key.md), [GUINode_FindDescendant](GUINode_FindDescendant.md), [GUINode_PlayShowHide](GUINode_PlayShowHide.md)
- Writes: [UIGadgetFFTOConfirmWindow](../structs/UIGadgetFFTOConfirmWindow.md)

## Notes

sub_14029C2C4 also writes +24 (the window node itself) and +32; this function overwrites +24 with the screen root afterwards.

## Open questions

? the meaning of the fourth argument, which is passed on to sub_14029C2C4.
