# GameUIManager_Construct

- **Address:** `0x1400D623C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *GameUIManager_Construct(void *manager)`
- **Callers:** GameTelemetryManager_Construct
- **Callees:** sub_1400C61BC

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the game's UI manager (g_GameUIManager, class GameUIManager, 0x1E70 bytes allocated and zeroed by GameTelemetryManager_Construct) and the controllers it holds inside it.

## Behavior

- V: among them the BattleMapPanelController at +0x170 (vtables at +0x170 and +0x178, +0x180 = 0): its 512 tile entries of 12 bytes from +0x188 (dword +0 = 0, word +4 = 0, dword +8 = 0; mov ecx, 200h counts them), then +0x1988 = 15, +0x198C .. +0x1998 = -1, word +0x199C = 1, 16 bytes from +0x19A0 = 0.
- V: the GuideController follows at +0x19B8 (vtables +0x19B8 and +0x19C0); FadeController at +0x90, TitleTransitionFadeController at +0x100.
- V: the controllers are put in the manager's list at +0x18 by their interface pointers (the panel's as manager + 0x178, the guide's as + 0x19C0).

## Referenced by

- Observed behaviours: [UiManagerTilePanel](../behaviors/UiManagerTilePanel.md)

## Open questions

None recorded.
