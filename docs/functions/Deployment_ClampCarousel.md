# Deployment_ClampCarousel

- **Address:** `0x1401F0BDC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Deployment_ClampCarousel(uint32_t *state)`
- **Callers:** Deployment_BuildCarousel, Deployment_UpdateCarousel
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Keeps the selected carousel candidate inside the list and works out the first of the cards shown.

## Behavior

- V: a negative selection becomes 0.

## Referenced by

- Called by: [Deployment_BuildCarousel](Deployment_BuildCarousel.md), [Deployment_UpdateCarousel](Deployment_UpdateCarousel.md)

## Open questions

None recorded.
