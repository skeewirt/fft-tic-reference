# EaseCurvesSetE

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071ECB0`
- **Rows:** 72 rows of 4 bytes
- **Keyed by:** curve * samples + step
- **Row layout:** [EaseSample](../structs/EaseSample.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the 16 x 8 effect grid and of the waves: 7 curves of 9 samples (up, down, S up, S down, bright in the middle, dark in the middle, full), then 9 other values, of which the outline of a round effect shape begins at the second. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: EffectCb_WavyScrollGrid16x8 and EffectCb_ScrollGrid16x8: curve * 9 + row corner; the curve is the emitter record's +78 (behavior EffectShapesDrawnOnThePicture)
- V: EffectCb_ProfiledTubeMesh reads from sample 64 on (0x14071EDB0; 4096, 3965, 3547, 2709, 0) (behavior EffectShapesDrawnInCode)

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens.

## Open questions

None recorded.
