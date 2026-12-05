# Sampler_BuildDesc

- **Address:** `0x14004BC90`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `void Sampler_BuildDesc(SamplerCache *cache, void *out, const uint32_t *words, unsigned int count)`
- **Callers:** SamplerCache_Get, sub_14004B778
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds one GPU sampler per sampler state word: filter, address modes, LOD bias, anisotropy, comparison and LOD range.

## Behavior

- V: per word w (bits 6..9 = 0x1C0 are first replaced by the cache's +472 setting when they read 0x1C0): Filter = (bit 6 -> 0x10) | (bit 9 -> 0x04) | (bit 8 -> 0x01) | (bit 27 -> 0x80), or 0x55 (| 0x80) when bits 6..9 are all set; in the D3D numbering 0x10 = minify linear, 0x04 = magnify linear, 0x01 = mip linear, 0x55 = anisotropic, 0x80 = comparison.
- V: AddressU / V / W = bits 0..1 / 2..3 / 4..5 plus 1; MipLODBias = the signed bits 10..19 / 32; MaxAnisotropy = (1, 2, 4, 6, 8, 10, 12, 16)[bits 24..26]; ComparisonFunc = bits 28..30 plus 1; BorderColor 0; MinLOD = bits 20..23; MaxLOD = 3.4e38 when bit 7 or 8 is set, else the same as MinLOD.
- V: the description is handed to the device's sampler-creation method; the cache keeps one sampler per word.

## Referenced by

- Called by: [SamplerCache_Get](SamplerCache_Get.md)

## Notes

Name is ours (was sub_14004BC90).

## Open questions

None recorded.
