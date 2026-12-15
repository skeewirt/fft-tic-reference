# CharaMenu_ApplyState

- **Address:** `0x1400EBFC4`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CharaMenu_ApplyState(CharaRenderMgr *mgr)`
- **Callers:** 38 call sites: the unit menus' input steps (the Status card's step sub_1403358FC, sub_140336F5C, JobScreen_UpdateState, JobChange_PreviewScreenStep and others), ContinuousConfirm_OnUpdate, ClassicMenu_RunScreenStack, LegacyWorldMenu_MainMenuTask
- **Callees:** sub_1400EBDCC, sub_1400EBE0C, sub_1400EBE64, sub_1400EBEBC, sub_1400E4B80, sub_1400ECE30, sub_1400EC488, sub_1400EC554, sub_1400ED604, sub_1400EBF10, sub_1400FB3B0, sub_1400FB7C8, sub_14011B874, sub_1402984A8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Makes the unit menus' requested state current and shows or hides the menu addons that state uses.

## Behavior

- V: reads the requested state (+13448) and the current one (+13452), then writes the requested state at +13452.
- V: then branches on the new state: each branch calls the addon switches sub_1400EBDCC, sub_1400EBE0C, sub_1400EBE64, sub_1400EBEBC and sub_1400E4B80 with 0 (hide) or 1 (show) for the addons of that state.
- V: state 0 hides them all and resets the menus (sub_1400ECE30, sub_1400EC488, sub_1400EC554, sub_1400ED604, sub_1400EBF10, sub_1400FB3B0, sub_1400FB7C8).
- V: state 1200 hides three addons and shows the one sub_1400EBE64 switches.
- V: in the 1000 branch the old state decides more: coming from 1004 it calls sub_14011B874 on the interface node, coming from 0 it calls sub_1402984A8 on that node's +200.
- I: so a screen of the unit menus is entered when this runs, with the state it comes from still readable at +13452 before the call.

## Referenced by

- Called by: [LegacyWorldMenu_MainMenuTask](LegacyWorldMenu_MainMenuTask.md), [sub_1403348A0](sub_1403348A0.md)

## Notes

The name is ours (the database label was sub_1400EBFC4). The state words read live: 1100 on Status, 1200 on its card.

## Open questions

? which addon each of the five switches stands for.
