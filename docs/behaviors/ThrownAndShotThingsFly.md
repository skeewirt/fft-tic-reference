# ThrownAndShotThingsFly

- **Kind:** observed behaviour
- **Scope:** engine (bows, crossbows, Throw Stone, Throw and thrown items)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EffectSequence_ProjectileFlight](../functions/EffectSequence_ProjectileFlight.md), [EffectSequence_ItemFlight](../functions/EffectSequence_ItemFlight.md), [EffectModel_Draw](../functions/EffectModel_Draw.md), [ProjectileArc_HeightAt](../functions/ProjectileArc_HeightAt.md), [Ai_SolveArcs](../functions/Ai_SolveArcs.md), [SceneUnit_StepSequence](../functions/SceneUnit_StepSequence.md), [BattleAnim_PickProjectile](../functions/BattleAnim_PickProjectile.md), [sub_140210AF0](../functions/sub_140210AF0.md), [g_AbilityEffectNumber](../globals/g_AbilityEffectNumber.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What flies from a unit to its target, how fast, along what way, and at which moment of the motion it starts. A tile is 28 units; a step is one game step, 60 a second.

## Behavior

- V: a bow (weapon type 12) flies the arrow model along an arc; a crossbow (type 11) the same model in a straight line; Throw Stone the stone; a thrown star the star model; every other thrown item, bombs and the chemist's items too, its icon, 16 x 16 and turned to the camera.
- V: a gun (type 10) flies nothing: its motions 80 to 82 have no launch command (seen live 2026-12-31: no flight).
- V: the straight ones move 8 units a step along the line in space, the arrow 7.375 x the cosine of its launch angle along the ground (seen live 2026-12-31: 8.0 for the crossbow, the stone and a knife; 5.214 at 45 degrees and 6.498 at a tangent of 0.537 for a bow).
- V: the arrow's height over its start after x units along the ground is x t - x x (1 + t t) / 336, t the tangent of the launch angle (ProjectileArc_HeightAt); t comes from Ai_SolveArcs: the low arc when it is clear, else the high one, to half the target's height. At a tile without a unit it is 1 (45 degrees), so the arrow ends in the air over the tile.
- V: every flight starts at two thirds of the user's look height.
- V: the arrow and the bolt point along their way; the stone turns by 256 and 128 of 4096 a step on two axes, the star by 256 on one.
- V (data): the launch is the command 0xFF 0xD9 of the body's sequence, one in each: for a bow or a crossbow (motions 83, 84, 85) 26 steps after its start for the body kinds of battle_type1 and 2, 28 for type3 and 4; for a throw (motion 76) 18 and 20. The command queues the flight, which sets itself up on its first step and moves from the next (seen live 2026-12-31: a bow set up at 26, first moved at 27).
- V: the hit (SceneUnit_LandWeaponStrike) is shown when the count of steps left is 2.
- V: the effect of a used or thrown item waits for it. Bit 0x800 of the action's number in g_AbilityEffectNumber (set for the abilities 368 to 381 and 393) keeps sub_140210AF0 from starting the effect beside the motion (0x140212CFC to 0x140212D3C), unless the body plays sequence 114 or 115; EffectSequence_ItemFlight starts it when its count of steps is 0 (dword_1418732C8 from 1 to 2).
- V (data): a gun's motions 80 to 82 have the strike (0xFF 0xDE) where a bow's and a crossbow's have the launch.

## Open questions

None recorded.
