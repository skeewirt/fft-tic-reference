# g_CasterResultBlock

- **Kind:** global
- **Address:** `0x14186AFC0`
- **Type:** `battle action data`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

ActionResult (46 bytes used): the acting unit's own result of the action in play, apart from the unit records; g_BattleCasterResult points at it. BattleAct_BuildResult resets it (0x140281D9C), formulas write the caster's effects through the pointer (a drain's heal, a recoil), BattleAct_BuildResult adds its own after the target loop (the end of the user's Invisibility, the HP cost of abilities 220 and 357), and Battle_ApplyCasterResult copies it over the actor's result block and applies it at the action's end (BattleAct_EndStep) and in the AI's simulation (Ai_SimulateActionOnTargets), after the targets' results

## Open questions

None recorded.
