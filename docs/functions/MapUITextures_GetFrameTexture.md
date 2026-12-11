# MapUITextures_GetFrameTexture

- **Address:** `0x1400D578C`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void *MapUITextures_GetFrameTexture(void *manager, int slot, int frame)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Returns the texture handle of a UI texture slot's frame from the 40-byte per-slot records.

## Behavior

- V: returns the handle of record (2 * slot + frame); when both pin flag bytes of the slot (manager +1840 / +1860) are non-zero it uses frame 0 whatever frame is asked (the reading notes cite 0x1400D57FC..0x1400D5816; the function ends at 0x1400D57FF, so the end of that range was not re-read).

## Open questions

None recorded.
