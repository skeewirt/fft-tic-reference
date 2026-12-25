# UnitInfoPanel_Fill

- **Address:** `0x140291490`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `__int64 UnitInfoPanel_Fill(void *panel, UnitInfoView *view, char playShow, char a4)`
- **Callers:** BattleMain_UpdateFrame, AfterBattle_ShowBraveFaithWarnings, AfterBattle_ShowLeavingUnits, sub_1400EB3AC, sub_140113F40, sub_140124748, sub_140148C4C, sub_14014A970, sub_1401AC6A8, sub_1402C1310
- **Callees:** BattleObjective_ShowsTarget, FaceWidget_SetFace, FormatArgs_Push, GUIComponentGauge_SetValue, GUINode_ApplyStateAtFrame, GUINode_FindState, GUINode_PlayState, GUINode_PlayStateAtFrame, GUINode_StopState, TextSlot_Apply, UnitPanel_FillJobLine

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes one unit's figures into a unit panel: face, name and job line, level, EXP, HP, MP, CT, Brave, Faith, zodiac sign and the three gauges.

## Behavior

- V: does nothing when the panel has no component (panel +40) or the view's byte +184 (empty) is set.
- V: keeps a copy of the view in the panel (view +80..+211 to panel +2208..+2339).
- V: the face goes through FaceWidget_SetFace (panel +1720) with the view's +156 and +196; the job line through UnitPanel_FillJobLine; the numbers are written to the text slots of the panel: level +160, EXP +164, HP +168 of +170, MP +172 of +174, CT +176, Brave +178, Faith +180, sign +182.
- V: the gauges are the components at panel +1664 / +1672 (HP), +1680 / +1688 (MP), +1696 (CT), +1704 / +1712 (the previewed HP and MP); each has its maximum written (at least 1) and its value set with GUIComponentGauge_SetValue.
- V: with a previewed HP (+208) or MP (+210) other than -1 and other than the present value, the gauge is set to the present value at once and then to the previewed one with its movement, so the difference is seen.

## State touched

- Calls: [BattleObjective_ShowsTarget](BattleObjective_ShowsTarget.md), [FaceWidget_SetFace](FaceWidget_SetFace.md), [FormatArgs_Push](FormatArgs_Push.md), [GUIComponentGauge_SetValue](GUIComponentGauge_SetValue.md), [GUINode_ApplyStateAtFrame](GUINode_ApplyStateAtFrame.md), [GUINode_FindState](GUINode_FindState.md), [GUINode_PlayState](GUINode_PlayState.md), [GUINode_PlayStateAtFrame](GUINode_PlayStateAtFrame.md), [GUINode_StopState](GUINode_StopState.md), [TextSlot_Apply](TextSlot_Apply.md), [UnitPanel_FillJobLine](UnitPanel_FillJobLine.md)

## Referenced by

- Called by: [BattleMain_UpdateFrame](BattleMain_UpdateFrame.md), [sub_1402C1310](sub_1402C1310.md)

## Open questions

? the fourth argument. ? the bits of the view's +200 beyond 0x01 and 0x1000.
