# UnitPanelLayoutTable

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 64 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The eight slots of a language's unit status panel layout (exe.ui.status_panel_layouts and exe.ui.panel_cell_group_pointers, 8 pointers per language): rect lists of panel kinds 0..3 and the frame piece lists.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="text_rects_kind0"></a>`0x0` | text_rects_kind0 | `pointer` | V | Text / field rect list of panel kind 0 (48 bytes: rects 0..3 used). |
| <a id="text_rects_kind1"></a>`0x8` | text_rects_kind1 | `pointer` | V | Kind 1 (60 bytes): rects 0, 1, 2, 3 and 4 (rect 4 is drawn into panel +1304); UnitPanel_FillEffectLine receives the pointer after two rects and uses a4[0..5] and a4[6..11]. |
| <a id="text_rects_kind2"></a>`0x10` | text_rects_kind2 | `pointer` | V | Kind 2 (36 bytes plus 4 padding): rects 0, 1, and 2 only when the unit has a name entry. |
| <a id="text_rects_kind3"></a>`0x18` | text_rects_kind3 | `pointer` | V | Kind 3 (48 bytes): rects 0..3. |
| <a id="frame_rects_kind0"></a>`0x20` | frame_rects_kind0 | `pointer` | V | Frame piece rect list of kind 0: 7 rects drawn into panel +1440 + 32 x i, only when word_142FEF6CC is 0. Stock: slots 4 and 5 hold one block for kinds 0 and 1. |
| <a id="frame_rects_kind1"></a>`0x28` | frame_rects_kind1 | `pointer` | V | Frame pieces of kind 1. |
| <a id="frame_rects_kind2"></a>`0x30` | frame_rects_kind2 | `pointer` | V | Frame pieces of kind 2 (stock: one block for kinds 2 and 3). |
| <a id="frame_rects_kind3"></a>`0x38` | frame_rects_kind3 | `pointer` | V | Frame pieces of kind 3. |

## Behavior

- V: Battle_UnitStatusFillAlt (0x140228C62..0x140228D2A) reads status_panel_layouts by language; sub_1402DF374 reads panel_cell_group_pointers + 64 x language group (0x1402DF8F1). The kind is the function's second argument: callers pass 0, 3 and 2 directly and 1 from MessageWindow_OpenMode1 and BattleTask_ActorForecastPanel.
- V: the two tables share slots 1..7 of every language (the same pointers); only slot 0 differs (status_panel_layouts slot 0 blocks at 0x140782DF8..0x140782EB8, panel_cell_group_pointers slot 0 at 0x14078D8A8..0x14078DA80, equal values).
- M: pool 0x1407B3038..0x1407B3584 (kinds 1..3 text blocks and the frame blocks of all four languages, 16 blocks) plus the slot 0 blocks; block sizes: kind 0 48 bytes, kind 1 60, kind 2 36 (+4), kind 3 48, frame 84.

## Referenced by

- Observed behaviours: [UnitPanelBlocksAreRewritten](../behaviors/UnitPanelBlocksAreRewritten.md)
- Read by: [Battle_UnitStatusFillAlt](../functions/Battle_UnitStatusFillAlt.md), [sub_1402DF374](../functions/sub_1402DF374.md)

## Notes

The blocks are live data that the panel code rewrites, see the behaviour UnitPanelBlocksAreRewritten.

## Open questions

None recorded.
