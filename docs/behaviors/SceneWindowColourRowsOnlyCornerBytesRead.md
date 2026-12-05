# SceneWindowColourRowsOnlyCornerBytesRead

- **Kind:** observed behaviour
- **Scope:** engine (battle scene window colours, 6 x 20 bytes)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [SceneWindow_ScaleCornerColours](../functions/SceneWindow_ScaleCornerColours.md), [BattleStart_ObjectiveTask](../functions/BattleStart_ObjectiveTask.md), [SceneWindowColourRow](../structs/SceneWindowColourRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Of a scene window colour row (struct SceneWindowColourRow) only the twelve corner colour bytes are read; the flag dword and the fourth byte of each colour are not.

## Behavior

- V: the only references to the table are four sites of BattleStart_ObjectiveTask, which build a row pointer (table + 20 x row, rows from word_1408093A4 and a loop counter, stepped by -20) and pass it only to SceneWindow_ScaleCornerColours.
- V: that routine copies row +4..+6, +8..+10, +12..+14 and +16..+18 (each times scale / 128; the scale is 128 from the objective task) into the vertices of a gouraud primitive at primitive +12, +24, +36 and +48; the dword at +0 and the bytes +7, +11, +15, +19 are read by no code.
- V: the eight bytes before the table are a separate item read by another routine through its own callers; the data after the table starts a different item.

## Open questions

None recorded.
