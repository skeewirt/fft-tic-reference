# ResultLabelScaleCurves

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x1407238B0`
- **Rows:** 10 blocks of 16 bytes
- **Keyed by:** block 0..9
- **Read by:** [ResultLabel_AnimateScale](../functions/ResultLabel_AnimateScale.md)
- **Row layout:** [FixedRampBlockRow](../structs/FixedRampBlockRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The scale curves of the battle result label pop-in: 16-bit fixed point (4096 = full size), read two blocks at a time as 16 frames. The label (a number or a text over a unit) is three sprite parts that ResultLabel_AnimateScale grows one after another over its first 21 frames. Verdict: engine-data (not drawn in Enhanced).

## Behavior

- V: curves (block pairs): part 1 = blocks 3 + 7 (0, 1060, 2048, 2896, 3574, 3956, 4096, 3584, 3584, 4096 ...), part 2 = blocks 0 + 5 (the same, 6 frames later), part 3 = eight zeros + block 2 (12 frames later); with bit 9 of the label kind word (+834): blocks 4 + 8, 1 + 6 and zeros + 9, a curve that overshoots to 6144 (1.5x) before settling at 4096
- V: the frame (+838, counted from 0) + 1 indexes the curve while it is below 21; frames 16..20 come from constants in the code (4096, and the tail of part 3)
- V: label kinds 0..15 (the number labels) take the three staggered curves; kinds 16, 32, 64 and 80 take the part 2 curve for all three parts; other kinds are drawn at 4096
- V: the copies are on the stack of ResultLabel_AnimateScale, which draws the parts only while qword_143CD9DA8 is 0; in Enhanced it is set (read in battle 2026-12-04), so the curves are computed but never drawn
- V (live 2026-12-04): with every block tripled in place, the damage, EXP and JP labels popped in at their usual size: the Enhanced labels are drawn by the HD interface with its own animation

## Notes

Our names. Tags: V. Formerly named EffectPoseBlendKeys.

## Open questions

None recorded.
