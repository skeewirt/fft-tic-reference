# UnitPanel_FillEffectLine

- **Address:** `0x140227CF8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 UnitPanel_FillEffectLine(__int64 panel, __int64 a2, __int64 a3, _WORD *layout)`
- **Callers:** Battle_UnitStatusFillAlt (layout mode 1)
- **Callees:** StatusList_BuildFromResultBlock, UnitPanel_SetSignalList, Status_PickHighestPriority, SceneObject_FindByUnitIndex

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the effect line of the unit status panel (the panel beside the action preview and the AI's target panel) from the current target's result block: damage, recovery, a stat change, or the statuses the action would add or remove.

## Behavior

- V: reads the result block at qword_142FF3CF8 (the current target); flag byte +39: bit 0x80 HP damage (+6), 0x40 HP recovery (+8), 0x20 MP damage (+10), 0x10 MP recovery (+12), then the word +14 and the byte +42 with bit 0x01.
- V: the bits are tested in that order and the first one set gives the only amount of the line (0x80, 0x40, 0x20, 0x10): a result with HP and MP damage names the HP damage alone. Seen live 2026-12-15: a result with bits 0x80 and 0x20 showed '8 Damage' while the HP and the MP bar of the target both showed their loss; over the hit unit both numbers appeared, HP first, then MP; with bit 0x20 alone the line read '29 MP Damage'.
- V: with bit 0x08 it picks the top status (Status_PickHighestPriority), builds the status list (StatusList_BuildFromResultBlock into a 40-byte stack buffer) and hands it to UnitPanel_SetSignalList.
- V (traced live 2026-11-17): called while the action preview is up (a forecast pass) and on enemy turns (the target panel); not called when an action's result shows over the hit unit.
- V: picks one of the four effect label rectangle tables by the text language (g_LanguageInfo +8) and reads rows of four bytes {x, y, width, height}: the row's bytes +0 and +1 are copied as two separate words (they are not one packed value), +2 and +3 as two more.
- V: rows 23, 18 and 19 are read by their first byte alone (offsets +0x5C, +0x48 and +0x4C of the table); the width byte of a row is also read on its own at 0x14022820E.
- V: with x + width <= 256 and y + height <= 256 for all 240 stock bytes of the four tables, the row is a rectangle {x, y, width, height} of four independent bytes in a 256 x 256 label picture.

## State touched

- Calls: [StatusList_BuildFromResultBlock](StatusList_BuildFromResultBlock.md), [UnitPanel_SetSignalList](UnitPanel_SetSignalList.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md)

## Referenced by

- Called by: [Battle_UnitStatusFillAlt](Battle_UnitStatusFillAlt.md)
- Observed behaviours: [HitLabelsAndThePanelEffectLineAreSeparateLists](../behaviors/HitLabelsAndThePanelEffectLineAreSeparateLists.md), [UnitPanelBlocksAreRewritten](../behaviors/UnitPanelBlocksAreRewritten.md)

## Notes

Name is ours.

## Open questions

? the meaning of the word +14 and the byte +42 labels.
