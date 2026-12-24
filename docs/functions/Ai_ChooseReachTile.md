# Ai_ChooseReachTile

- **Address:** `0x140321394`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long Ai_ChooseReachTile(int limit, int nearest)`
- **Callers:** Ai_PlanApproach, Ai_PlanKeepRange, Ai_PickMoveTileKeepingRange, sub_14038BC00, sub_14038D65C
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Chooses the best tile of the step's reach set within a distance of the target, and writes it as the step's tile.

## Behavior

- V: the step is byte 0 of qword_1418724CD; its tile goes to dword_141872364[step] (x, level, y, 0).
- V: the worth of a tile is its near score plus its plan worth << 16 (0x141871814, 0x141871C94, read as g_AiCurrentAction + 0x174 + tile and + 0x5F4 + 2 x tile), as a signed number.
- V: nearest = 0: the lowest worth, the nearer of equals; nearest = 1: the nearest tile, the lower worth of equals (the limit follows the tile taken).
- V: tiles are looked at level by level, row by row, x from 0: the first of equals is kept. Returns 1 when one was found.

## Referenced by

- Called by: [Ai_PickMoveTileKeepingRange](Ai_PickMoveTileKeepingRange.md), [Ai_PlanApproach](Ai_PlanApproach.md), [Ai_PlanKeepRange](Ai_PlanKeepRange.md), [sub_14038BC00](sub_14038BC00.md), [sub_14038D65C](sub_14038D65C.md)
- Observed behaviours: [AiTileStorageIsSixteenBySixteen](../behaviors/AiTileStorageIsSixteenBySixteen.md), [HurtAiUnitsRetreat](../behaviors/HurtAiUnitsRetreat.md)

## Open questions

None recorded.
