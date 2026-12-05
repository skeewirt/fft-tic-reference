# BattleTask_StatusPanelMode3

- **Address:** `0x140229D84`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `__int64 BattleTask_StatusPanelMode3(void)`
- **Callers:** BattleAction_RunScript (display program 4)
- **Callees:** sub_140226E44, Battle_UnitStatusFillAlt

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

A battle display task: refreshes the scene and starts the alternate unit status panel in mode 3 (the second target-side panel).

## Behavior

- V: sub_140226E44 (scene refresh), word_140808410 = 2 (3072 when the top bit of the word a0_6 is set), then Battle_UnitStatusFillAlt(word_1408081F8, 3, tbl_UiStatusNumbersTargetA, unk_140783320).
- V: battle display program 4 runs it as task 2 (slot 12, tag 58); table exe.battle.display_programs.

## State touched

- Calls: [sub_140226E44](sub_140226E44.md), [Battle_UnitStatusFillAlt](Battle_UnitStatusFillAlt.md)

## Notes

Name is ours (was sub_140229D84).

## Open questions

None recorded.
