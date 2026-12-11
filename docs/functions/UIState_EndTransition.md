# UIState_EndTransition

- **Address:** `0x1401DDA5C`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void UIState_EndTransition(int state)`
- **Callers:** TitleMenu_Build
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Ends the UI fade state given (fade +24 = 0).

## Behavior

- I: used by TitleMenu_Build after the menu is shown.
- V (2026-12-03): the reverse of UIState_BeginTransition: a reverse fade over the Transition row's end_fade_time seconds (sub_1401163C4, which calls sub_1400E3DF8); the state's +0x10 takes that time.

## Referenced by

- Called by: [BattleEvent_StartFromVar39](BattleEvent_StartFromVar39.md), [BattleMessage_TickVoiceDelay](BattleMessage_TickVoiceDelay.md), [Boot_Update](Boot_Update.md), [OpeningScene_Start](OpeningScene_Start.md), [OpeningTask_10](OpeningTask_10.md), [TitleScene_Task](TitleScene_Task.md), [TitleScene_Update](TitleScene_Update.md), [UISaveLoad_StateEnter](UISaveLoad_StateEnter.md)
- Observed behaviours: [FadeLayerRequesterMasks](../behaviors/FadeLayerRequesterMasks.md), [TransitionRowColumns](../behaviors/TransitionRowColumns.md)

## Open questions

None recorded.
