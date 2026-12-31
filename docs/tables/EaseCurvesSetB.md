# EaseCurvesSetB

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EB20`
- **Rows:** 44 rows of 4 bytes
- **Keyed by:** curve * samples + step
- **Row layout:** [EaseSample](../structs/EaseSample.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the effect spirals: 7 curves of 6 samples (up, down, S up, S down, bright in the middle, dark in the middle, full), one sample a ring, and two spare samples. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: read only by EffectCb_SpiralOverlay and EffectCb_SpiralAtUnit: curve * 6 + ring; the curve is the emitter record's +78 (behavior EffectShapesDrawnOnThePicture)

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens.

## Open questions

None recorded.
