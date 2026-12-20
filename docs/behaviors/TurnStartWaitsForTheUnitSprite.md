# TurnStartWaitsForTheUnitSprite

- **Kind:** observed behaviour
- **Scope:** battle, the start of any unit's turn (player, guest or enemy)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_140210AF0](../functions/sub_140210AF0.md), [g_BattleState](../globals/g_BattleState.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Before a unit's turn goes on to its command menu or its AI, the battle sits in state 17 until the unit's scene object (its sprite) reports it is still; a sprite that never settles holds the battle there.

## Behavior

- V: sub_140203DA0 sets g_BattleState (0x140C6B1CC) to 17, copies the actor scene object's tile bytes +136..+138 to +144..+146, clears its dword +164 and sets dword +72 to 0x2000.
- V: state 17 in sub_140210AF0 runs sub_1401FE59C on the actor's scene object every frame (it steps the object's motion state, byte +139) and calls sub_140203ED4 (state 18, which queues the turn's start message, BattleMsg_Dispatch kind 16) only when byte +139 is 0, dword +164 is at least byte +168 and g_ActionEffectBusy is 0.
- V (live, 2026-12-20): the scene objects of units standing still read +139 = 0 and +140..+142 = their own tile.
- V (live, 2026-12-20, once): a unit whose battle record tile (+0x4F, +0x50) had been written away from where its sprite stood, while it was KO'd, then revived and turned to the player's side, began its turn with its scene object at +139 = 6 (7 a moment after it was set to 0) and +140..+142 = (255, 5, 0): the battle stayed in state 17, nothing moved and no input was taken. Writing the record tile back did not end it.
- I: at a turn start the sprite takes the record's tile as where it must be, and walks there; a tile it cannot reach leaves the walk unfinished.

## Notes

Names of the four functions are not given yet: what each state is for is only partly read.

## Open questions

? the meaning of +139's values (6 and 7 above); ? +164 / +168 (a frame count against a minimum?).
