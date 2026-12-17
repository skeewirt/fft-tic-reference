# BattleView_MoveFree

- **Address:** `0x1401F8D90`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleView_MoveFree(void *view, int held)`
- **Callers:** sub_140210AF0
- **Callees:** Input_ActionBit, sub_1401F89F4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the battle camera by hand, up and down as well as sideways, and keeps it within the map's limits.

## Behavior

- V: the way comes from the held actions 0xDD to 0xE0 (UIKeyAssign rows move_foreward, move_backward, move_left, move_right: W, S, A, D, the arrow keys, the d-pad), times the speed at view +28, and from the mouse's way (battle control block +88 and +92) while the bytes +70 set and +74 clear say the view is dragged.
- V: the height (renderer +147704, downward) stays between -(view +20) and -(view +24); x and y stay within the map and view +16 tiles around it. With view +32 set a height past the limit is turned into a way along the ground.
- V: view +20 and +24 come from the map's variation, columns view_lowest and view_highest, as (value * 12 - 36) * 4096 (MapBlock_ApplyLayerCommand).

## Notes

Called while the view's mode (its first dword) is 1, the game is not paused and the flag 0x140D3A85C is 1; with mode 0 BattleView_MoveOnGround is called. Seen live 2026-12-16 (map 85): the flag is 1 in the preview of an attack (g_BattleState 25) and 0 in the command menu, the choice of a tile or target, the facing prompt, the status screen and the battlefield view, where the same keys move the tile cursor. In the preview the height stopped at 147456 and at -1179648, the two limits exactly.

## Open questions

?: when the flag is 1 in g_BattleState 2 (sub_14020300C).
