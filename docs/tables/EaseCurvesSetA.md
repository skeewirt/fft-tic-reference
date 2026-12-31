# EaseCurvesSetA

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EA40`
- **Rows:** 56 rows of 4 bytes
- **Keyed by:** curve * samples + step
- **Row layout:** [EaseSample](../structs/EaseSample.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the effect shapes with 9 rings or 8 pieces, set a: 6 curves of 9 samples (up, down, S up, S down, bright in the middle, full) and two spare samples. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring or piece and shifts right by 12.
- V: read only by effect callbacks: EffectCb_TubeMesh8x8, EffectCb_RoundMesh16x8, EffectCb_ProfiledTubeMesh, EffectCb_RibbonBurst8x8 and EffectCb_RibbonBurstWithHeads; the row is the emitter record +60 of the shapes (seen live 2026-12-31: read by EffectCb_TubeMesh8x8 while a tube was drawn).

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens.

## Open questions

None recorded.
