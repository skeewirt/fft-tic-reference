# BattleCamera_CursorMarginStep

- **Address:** `0x140202100`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void BattleCamera_CursorMarginStep(void)`
- **Callers:** sub_14020CC50
- **Callees:** Battle_FindUnitNodeAt, sub_140201590, sub_140201690, sub_140201718

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Moves the battle camera when the cursor tile's screen position leaves the central region, taking the height of the unit standing on the tile into account.

## Behavior

- V: runs only while dword_140D3A888, dword_140D3A870, dword_140D3A880 and dword_140D3A85C are all 0.
- V: finds the unit node on the cursor tile (Battle_FindUnitNodeAt) and, when there is one, lowers the test position by ((SpriteLookAttributes byte +3 of its look >> 1) x [g_CharaRenderer + 0x240D0]) >> 12.
- V: a cursor in x 202..310 and y 88..152 (less that offset) clears the camera step (xmmword_140C75798); in x 173..339 and y 72..168 it takes sub_140201590 (the slow step); otherwise sub_140201690 (the double step); the step is applied with sub_140201718.

## State touched

- Calls: [Battle_FindUnitNodeAt](Battle_FindUnitNodeAt.md)

## Notes

The second use of the look height byte as a cursor-tile screen offset.

## Open questions

? which callers reach this function rather than BattleCamera_FollowStep.
