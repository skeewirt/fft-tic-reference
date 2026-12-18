# GameUIManager_Destroy

- **Address:** `0x1400D6984`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void **GameUIManager_Destroy(void *manager)`
- **Callers:** sub_1400B39E8, sub_1400B4C50
- **Callees:** sub_1400D68C8, sub_1400D67F8, sub_1400D6734

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes the UI manager's controllers down in the reverse order of GameUIManager_Construct (the vtables put back to their base classes, the manager's list emptied).

## Behavior

- V: the BattleMapPanelController's two vtables (+0x170, +0x178) and the GuideController's (+0x19B8, +0x19C0) are among those reset.
- V: sub_1400B4C50 (the scalar deleting destructor) calls it and frees 0x1E70 bytes; sub_1400B39E8 (the shutdown) calls it and frees the same size.

## Referenced by

- Observed behaviours: [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
