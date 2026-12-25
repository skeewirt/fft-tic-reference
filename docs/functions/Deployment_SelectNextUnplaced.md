# Deployment_SelectNextUnplaced

- **Address:** `0x1401F4898`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Deployment_SelectNextUnplaced(void *state)`
- **Callers:** Deployment_AdvanceToNextPlace, Deployment_HandleInput
- **Callees:** Deployment_CountPlaced

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts the carousel selection on the next listed unit that is not placed.

## Behavior

- V: it starts after the last placed unit and goes round the end; returns 0 when all are placed, with the selection unchanged.

## State touched

- Calls: [Deployment_CountPlaced](Deployment_CountPlaced.md)

## Referenced by

- Called by: [Deployment_AdvanceToNextPlace](Deployment_AdvanceToNextPlace.md), [Deployment_HandleInput](Deployment_HandleInput.md)

## Open questions

None recorded.
