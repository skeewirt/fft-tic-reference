# EaseCurvesSetG

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EFB0`
- **Rows:** 6 rows of 8 bytes
- **Keyed by:** pair index, from / to
- **Row layout:** [EaseEndpoints](../structs/EaseEndpoints.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the effect surface with one row (two rings): 6 pairs of samples (up, down, up, down, none, full). Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: read only by EffectCb_SweptSurfaceMeshHalf: curve * 2 + ring; the curve is the emitter record's +60 (behavior EffectShapesDrawnInCode)
- V (data): curve 4 is 0, 0: with it the surface has no brightness

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens.

## Open questions

None recorded.
