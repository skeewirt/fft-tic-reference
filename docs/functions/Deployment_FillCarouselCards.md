# Deployment_FillCarouselCards

- **Address:** `0x1401F0FD0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Deployment_FillCarouselCards(int *state, int first, uint8_t flag)`
- **Callers:** Deployment_BuildCarousel, Deployment_RejoinEditedUnit, Deployment_UpdateCarousel
- **Callees:** SceneVar_Read

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Fills the nine cards of the deployment carousel.

## Behavior

- V: a card gets the placed mark when its record is in the placed list, the lock when event variable 511 is set and the record is party record 0, and the favourite icon from the party unit byte +372.

## State touched

- Calls: [SceneVar_Read](SceneVar_Read.md)

## Referenced by

- Called by: [Deployment_BuildCarousel](Deployment_BuildCarousel.md), [Deployment_RejoinEditedUnit](Deployment_RejoinEditedUnit.md), [Deployment_UpdateCarousel](Deployment_UpdateCarousel.md)

## Open questions

None recorded.
