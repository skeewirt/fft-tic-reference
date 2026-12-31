# EaseCurvesSetF

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x14071EDD0`
- **Rows:** 120 rows of 4 bytes
- **Keyed by:** curve * samples + step
- **Row layout:** [EaseSample](../structs/EaseSample.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Brightness curves of the effect ribbon with 16 pieces: 7 curves of 17 samples (up, down, S up, S down, bright in the middle, dark in the middle, full for 9 samples and black for 8) and one spare sample. Verdict: engine-data.

## Behavior

- V: samples 0..0x1000; a reader multiplies the colour by the sample of a ring, corner or piece and shifts right by 12.
- V: read only by EffectCb_RibbonBurst4x16: curve * 17 + piece; the curve is the emitter record's +78 (behavior EffectRibbonTrails)
- V (data): curve 6 is 4096 for its first 9 samples and 0 for the other 8: with it only one half of a ribbon is bright

## Notes

Our names. Tags: V. Corrected 2026-12-31: it was described as a curve of old menu screens. The curves were said to have 33 steps.

## Open questions

None recorded.
