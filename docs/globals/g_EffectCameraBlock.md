# g_EffectCameraBlock

- **Kind:** global
- **Address:** `0x1411A3860`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `void *`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Pointer to section 7 of the loaded effect file, the timeline (format EffectTimeline: header words, the main timeline, the lead-in and closing tracks and the camera keys); g_EffectTimelineTracks is the same + 8. Its lead-in and closing camera tables (+5392.. / +5518.. and +5856.. / +5982..) are zeroed and shifted by a RefinedVFXCameraControl row when an effect row is loaded.

## Open questions

None recorded.
