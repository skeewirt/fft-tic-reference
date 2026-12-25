# Deployment_UpdateCarousel

- **Address:** `0x1401F36A0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Deployment_UpdateCarousel(void *state, char flag)`
- **Callers:** sub_1401EF0D8, Deployment_StepState, Deployment_HandleInput, sub_1401F358C
- **Callees:** Deployment_ClampCarousel, Deployment_FillCarouselCards

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies a changed carousel selection: scrolls the cards and shows the unit's details.

## Behavior

- V: answers 1 when something changed.

## State touched

- Calls: [Deployment_ClampCarousel](Deployment_ClampCarousel.md), [Deployment_FillCarouselCards](Deployment_FillCarouselCards.md)

## Referenced by

- Called by: [Deployment_HandleInput](Deployment_HandleInput.md), [Deployment_StepState](Deployment_StepState.md), [sub_1401EF0D8](sub_1401EF0D8.md)

## Open questions

None recorded.
