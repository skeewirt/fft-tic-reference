# EaseCurvesSetC

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EBD0`
- **Rows:** 20 rows of 4 bytes
- **Keyed by:** curve * samples + step
- **Row layout:** [EaseSample](../structs/EaseSample.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the swept effect surface: 6 curves of 3 samples (up, down, up, down, bright in the middle, full) and two spare samples. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: read only by EffectCb_SweptSurfaceMesh: curve * 3 + ring; the curve is the emitter record's +60 (behavior EffectShapesDrawnInCode)

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens. Curve 5 was said to be dark in the middle; it is full.

## Open questions

None recorded.
