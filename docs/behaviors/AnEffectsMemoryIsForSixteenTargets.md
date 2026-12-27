# AnEffectsMemoryIsForSixteenTargets

- **Kind:** observed behaviour
- **Scope:** engine (battle effects)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EffectPools_Init](../functions/EffectPools_Init.md), [EffectScriptCtx_Alloc](../functions/EffectScriptCtx_Alloc.md), [EffectEmitter_Spawn](../functions/EffectEmitter_Spawn.md), [EffectHeap_Alloc](../functions/EffectHeap_Alloc.md), [EffectScript_OpRunTargetTimeline](../functions/EffectScript_OpRunTargetTimeline.md), [Effect_RunStateMachine](../functions/Effect_RunStateMachine.md), [EffectRequest](../structs/EffectRequest.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The game plays one battle effect at a time, from one set of script contexts, particles, sprite nodes and heap. Its sizes are for 16 targets, and none of the four has a clean way out when it is used up.

## Behavior

- V: 16 script contexts. With none free EffectScriptCtx_Alloc empties the list of running ones, and the effect ends.
- V: 512 particles. With none free EffectEmitter_Spawn goes on with address 0.
- V: 512 sprite nodes, one for each particle that shows a sprite. The function that takes one does not test for the end.
- V: a heap of about 1 MB (from the end of the loaded effect file up to 0x141982E00) for the particles, the sprites' piece lists, the callbacks' meshes and the ring of 0x10000 bytes for draw packets. With no block large enough EffectHeap_Alloc searches for ever.
- V: an effect with a script for each target (opcode 0x29) starts them a fixed number of frames apart, so how many run at a time depends on that distance and on how long one lasts. The effect's own script has a context too: 16 targets' scripts at a time are one too many, and the last one meets the empty list.
- V: what a target's script does is told apart by one word, its context's +42, the target's place in the request. Five callbacks, EffectEmitter_Spawn and three runners of the timeline read its low byte only.

## Notes

See also CodeThatGoesOverAnActionsTargetsWorksWithSixteen.

## Open questions

None recorded.
