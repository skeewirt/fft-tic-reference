# EaseCurvesSetD

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EC20`
- **Rows:** 36 rows of 4 bytes
- **Keyed by:** curve * samples + step
- **Row layout:** [EaseSample](../structs/EaseSample.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the 6 x 4 effect grid: 7 curves of 5 samples (up, down, S up, S down, bright in the middle, dark in the middle, full), one a row corner from top to bottom, and one spare sample. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: read only by EffectCb_ScrollGrid6x4: curve * 5 + row corner; the curve is the emitter record's +78 (behavior EffectShapesDrawnOnThePicture)

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens.

## Open questions

None recorded.
