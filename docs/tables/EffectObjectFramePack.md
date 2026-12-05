# EffectObjectFramePack

- **Kind:** table
- **Area:** [Graphics](../areas/graphics.md)
- **Storage:** Executable (initialised data)
- **Address:** `0x1407B1380`
- **Rows:** 107 frames
- **Keyed by:** frame index (effect object byte +411)
- **Read by:** [EffectObject_BuildFrameQuad](../functions/EffectObject_BuildFrameQuad.md)
- **Row layout:** [EffectObjectFrameRecord](../structs/EffectObjectFrameRecord.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The frames an effect object draws as a textured quad: a header, an index of 107 offsets and 107 records of 28 bytes (texture rectangle and four corner points). Verdict: designer-data.

## Behavior

- V: +0 dword 1, +4 word 2 = the offset of the index from +4; the index (+6, 107 words) holds the offset of each frame record from +4: 0xD8, 0xF4 ... step 28, so frame n is record n
- V: EffectObject_BuildFrameQuad (called by EffectObject_Step) reads the offset of the object's frame (byte +411) and the record, and is the only reader of the block
- V (live, the census): read 3,630 times during one summon (2026-12-05)
- V: the records are the in-place table exe.effect.object_frames

## Notes

Our names. Tags: V. Formerly named UnitSpritePosePack.

## Open questions

None recorded.
