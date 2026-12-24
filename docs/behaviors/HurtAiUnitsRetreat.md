# HurtAiUnitsRetreat

- **Kind:** observed behaviour
- **Scope:** engine
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_CheckRetreat](../functions/Ai_CheckRetreat.md), [Ai_ChooseModeAndTarget](../functions/Ai_ChooseModeAndTarget.md), [Ai_NearestUnit](../functions/Ai_NearestUnit.md), [Ai_PlanStart](../functions/Ai_PlanStart.md), [Ai_ChooseReachTile](../functions/Ai_ChooseReachTile.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An AI unit in Critical (or Toad) first picks the best tile to stand on and only then looks for an action from there; an AI unit of the player's side already goes to a healer or a crystal at a third of its HP.

## Behavior

- V (code read): both sides: a unit in Critical or Toad, with another unit of its side standing and not all of them in one of the two, is planned by sub_14038D65C: every tile it can reach is scored, the best is taken, equals by the greatest distance from its foes, and then its actions are tried from that one tile.
- V (code read): side 0 (the player's side) only: at 44 / 128 of its HP or less the unit's target is the nearest crystal or unit of its side that gives HP; sub_140320F2C then walks toward it, keeping within the reach byte of the unit's profile (+15).
- V (seen live 2026-12-24): a goblin in Critical with a foe within its attack reach went to a tile where it gained HP at its turn's end instead of attacking; the same goblin at the same HP without the Critical status attacked.
- V (seen live 2026-12-24): an AI guest at 12 of 76 HP without the Critical status walked to within 5 tiles of its healer in one turn and up to it in the next, toward the foes.

## Open questions

None recorded.
