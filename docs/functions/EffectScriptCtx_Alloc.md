# EffectScriptCtx_Alloc

- **Address:** `0x14031A994`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned short EffectScriptCtx_Alloc(void *script, short start, short parent)`
- **Callers:** EffectScript_OpSpawnChild, EffectScript_OpRunTargetTimeline
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Takes a free effect script context (312 bytes) from the free list, starts it at an offset of a script and clears its state.

## Behavior

- V: the contexts are an array at word_141D33110 (156 words each); word_141873190 heads the free list and word_1418732D0 the running list; the context's word 0 links them. Returns 0 when the free list is empty.
- V: sets +4 parent, +6 start offset, +8 script base, bit 0 of +34 (running), the dword +32 = 0x10000, +36 = -1, clears the child slots, counters, callback slots and track arrays, and +308.
- V (2026-12-26): with an empty free list it has already changed the lists before it returns 0: context 0's link takes the head of the running list and that head becomes 0, so the running list is empty from then on and the effect ends (0x14031A9BC..0x14031A9E8).
- V (2026-12-26): 16 contexts can be in use at a time (records 1 to 16), and the script of the effect itself has one of them.

## Referenced by

- Called by: [EffectScript_OpRunTargetTimeline](EffectScript_OpRunTargetTimeline.md), [EffectScript_OpSpawnChild](EffectScript_OpSpawnChild.md)
- Observed behaviours: [AnEffectsMemoryIsForSixteenTargets](../behaviors/AnEffectsMemoryIsForSixteenTargets.md), [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)

## Notes

Name is ours (was sub_14031A994).

## Open questions

? what the dword +32 = 0x10000 is (opcodes 0x16..0x18 test its low word).
