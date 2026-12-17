# BattleView_MoveOnGround

- **Address:** `0x1401F8A7C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long BattleView_MoveOnGround(void *view, char keys)`
- **Callers:** sub_140209218, sub_140210AF0
- **Callees:** sub_1401FED70, sub_1400D3AD8, sub_1401F89F4

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the battle camera by hand along the ground at the height it has.

## Behavior

- V: a dragged view moves along the ground in the direction of the drag, whatever the camera's angle is; the height does not change. x and y stay within the map and view +16 tiles around it.
- V: with keys set the tile cursor's keys are asked first (sub_1401FED70).

## Open questions

None recorded.
