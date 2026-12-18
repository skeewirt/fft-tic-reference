# BattleAndAiShareOneGenerator

- **Kind:** observed behaviour
- **Scope:** engine (random numbers)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Battle_Rand15](../functions/Battle_Rand15.md), [Rng_Percent](../functions/Rng_Percent.md), [AiTiles_TakeRandom](../functions/AiTiles_TakeRandom.md), [Ai_PlanApproach](../functions/Ai_PlanApproach.md), [sub_14038BF34](../functions/sub_14038BF34.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Battle rolls and the AI's random choices draw from one generator, and other code draws from it at moments that depend on frame timing: writing its state does not replay a fight.

## Behavior

- V: four words at xmmword_1408E5FC8, a xorshift step written out in each place that draws (481 references).
- V: Battle_Rand15 gives 0x4000 without drawing while g_BattleSimulating is set (the AI's look-ahead).
- V (seen live 2026-12-17, Mandalia): the same mid-battle autosave and the same 16 bytes written into the generator gave the same enemy moves twice, but different hits.

## Open questions

None recorded.
