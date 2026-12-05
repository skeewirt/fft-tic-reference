# MapTextures_InitSet

- **Address:** `0x1400CA3C0`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void MapTextures_InitSet(void *set)`
- **Callers:** CharaRenderer_Init
- **Callees:** memset

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears a map texture set to its empty state (MapTextures_Reset is a different function, 0x1400CA95C).

## Behavior

- V: clears the 21 x 201 texture handles and their 'shared' flags, the per-slot pairs at +50748 / +50752 + 8 x slot, the per-slot bytes at +51208, then the fields +50924..+50948 (map id -1, kind index -1, slot -1) and the 256-byte name buffer.

## Open questions

None recorded.
