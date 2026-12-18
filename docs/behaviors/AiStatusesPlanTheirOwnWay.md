# AiStatusesPlanTheirOwnWay

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_14038BC00](../functions/sub_14038BC00.md), [sub_14038BF34](../functions/sub_14038BF34.md), [AiTiles_TakeRandom](../functions/AiTiles_TakeRandom.md), [sub_14038C47C](../functions/sub_14038C47C.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Some statuses replace the AI's plan: Confusion tries the unit's commands at random, Berserk and Vampire go for the nearest unit, Chicken only weighs where to stand.

## Behavior

- V: sub_14038BC00 reads the acting unit's status bytes: +99 & 4 Chicken, +98 & 4 Vampire, +98 & 0x10 Confusion, +99 & 8 Berserk.
- V: Confusion: the commands of the unit's AI table marked usable are drawn at random (one draw of the generator each) and tried at random target tiles (AiTiles_TakeRandom) until one fits; then toward the nearest unit.
- V: a command of kind 3 draws its set from four (the bytes at 0x140684E44) and its ability from the list, and the two learned slots it needs (414 + 0..3, 418 + 0..3), up to 18 draws each.

## Open questions

None recorded.
