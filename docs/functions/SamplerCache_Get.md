# SamplerCache_Get

- **Address:** `0x14004BA58`
- **Area:** [Graphics](../areas/graphics.md)
- **Prototype:** `int SamplerCache_Get(SamplerCache *cache, void *set, const uint32_t *words, char count)`
- **Callers:** sub_14005A3E8 (the render thread's binding step)
- **Callees:** Sampler_BuildDesc, sub_1400673E8

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds a run of sampler state words in the cache (or adds it, building the samplers) and returns its index.

## Behavior

- V: under the cache's lock it searches the stored words (cache +432 .. +440) for the same run with memcmp; when none matches it appends the words and builds their samplers with Sampler_BuildDesc.

## State touched

- Calls: [Sampler_BuildDesc](Sampler_BuildDesc.md)

## Notes

Name is ours (was sub_14004BA58).

## Open questions

None recorded.
