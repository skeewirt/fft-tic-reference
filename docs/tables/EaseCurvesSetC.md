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

Easing curve set c: 6 curves of 3 samples (up, down, up, down, bright in the middle, dark in the middle) and two spare samples. Verdict: engine-data.

## Behavior

- V: dword samples in 0..0x1000; the curves repeat a few shapes (ramp up, ramp down, ease-in-out up and down, bump, constant 1.0); readers multiply a distance by the sample and shift right by 12
- V (corrected 2026-12-31): EffectCb_SweptSurfaceMesh: curve * 3 + ring; the curve is the emitter record's +60 (behavior EffectShapesDrawnInCode)

## Notes

Our names. Tags: V layout, I meaning.

## Open questions

- ?: which animation uses which curve row
