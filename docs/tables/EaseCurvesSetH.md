# EaseCurvesSetH

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EFE0`
- **Rows:** 7 rows of 12 bytes
- **Keyed by:** curve 0..6, 3 samples
- **Row layout:** [EaseSample3](../structs/EaseSample3.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the 2 x 2 effect grid: 7 curves of 3 samples (up, down, up, down, bright in the middle, dark in the middle, full), one a row corner from top to bottom. Other data follows from +84. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: EffectCb_ScrollGrid2x2: table + curve * 12 + 4 x row corner; the curve is the emitter record's +78 (behavior EffectShapesDrawnOnThePicture)
- V (data): 44 bytes with small numbers follow; EffectCb_EventPointEmitters and EffectCb_EventPointEmitters3 have references into this object

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens.

## Open questions

- ?: what the bytes from +84 mean
