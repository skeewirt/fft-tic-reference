# AiSumsOverAllUnitsAreNarrow

- **Kind:** observed behaviour
- **Scope:** engine (battle AI)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Ai_PlanStart](../functions/Ai_PlanStart.md), [Battle_AITurnRun](../functions/Battle_AITurnRun.md), [g_AiNearScore](../globals/g_AiNearScore.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Two sums the battle AI takes over all units are kept in a byte and in a signed word, and are not tested for running over.

## Behavior

- V: how near a tile is to the units the AI goes for: 10 less the distance of each within 10 steps, one byte a tile (g_AiNearScore, 576 bytes). It is read at 0x14032146B and 0x14038948B and added to the tile's worth in the high half of a dword.
- V: with two units on every tile around it (both levels), a tile comes to 255 with 31 units; the sum starts again at 0 beyond that.
- V: the worth of a trial: the share of every unit, added in a signed 16-bit word (0x1418716D2, 0x14038A9D3).

## Open questions

None recorded.
