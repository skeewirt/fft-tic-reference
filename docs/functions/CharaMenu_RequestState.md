# CharaMenu_RequestState

- **Address:** `0x1400EBF88`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void CharaMenu_RequestState(CharaRenderMgr *mgr, int state)`
- **Callers:** 40 callers: the unit menus' input steps (the Status card's step sub_1403358FC, JobScreen_UpdateState, JobChange_PreviewScreenStep and others), LegacyWorldMenu_MainMenuTask
- **Callees:** sub_14011C62C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Asks the unit menus for a new screen state: writes it as the next state, which CharaMenu_ApplyState makes current.

## Behavior

- V: writes the state at mgr +13448 (the next state).
- V: when the current state (+13452) is 1000, it also calls sub_14011C62C(node, 0) on the node at +64 of the interface object at [[0x143CD9DA8] + 16] + 88, when that node exists.
- V: states seen live in g_CharaRenderMgr: 1100 on the Status screen, 1200 on its Equip & Abilities card; Remove All Equipment's confirm runs in 1206 and Optimize Equipment in 1205.
- I: 1000 is the roster (the state the 1000 branch of CharaMenu_ApplyState sets up), 1201 the card's item list (the card's input step shows the list's detail in that state) and 13xx the Change Job screens opened from Status (1301 follows an ability learned on the Learn Abilities list).

## Referenced by

- Called by: [LegacyWorldMenu_MainMenuTask](LegacyWorldMenu_MainMenuTask.md)

## Notes

The name is ours (the database label was sub_1400EBF88). The manager is g_CharaRenderMgr in every caller read.

## Open questions

? what the node call made in state 1000 does.
