# EffectScript_OpJumpAfterTargets

- **Address:** `0x14031B4A8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long EffectScript_OpJumpAfterTargets(EffectScriptCtx *ctx)`
- **Callers:** EffectScript_Run (opcode 0x1E)
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Effect script opcode 0x1E: jumps once the frame counter has passed the per-target timeline.

## Behavior

- V: handler of the effect script table (tbl_EffectScriptHandlers, 120 slots, index = the low 9 bits of the instruction word), called by EffectScript_Run with the 312-byte script context (+6 instruction offset, +8 script base); a result of 1 goes on with the next instruction, 0 yields for the frame.
- V: the end = g_EffectCameraBlock +2 + +4 + +10 + +6 x (target count word_141873080 - 1); below it the script goes on, otherwise the offset becomes the word at +2.
- V: instruction length 4 bytes.

## Referenced by

- Reads file formats: [EffectTimeline](../formats/EffectTimeline.md)

## Notes

Name is ours (was sub_14031B4A8).

## Open questions

None recorded.
