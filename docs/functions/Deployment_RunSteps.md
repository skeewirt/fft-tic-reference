# Deployment_RunSteps

- **Address:** `0x1401F008C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `uint64_t Deployment_RunSteps(void *state)`
- **Callers:** sub_140210AF0
- **Callees:** Deployment_RunScreen

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The deployment state's step counter (state +0x30).

## Behavior

- V: 100 = the screen is live, 400..410 = leaving, then battle state 84.

## State touched

- Calls: [Deployment_RunScreen](Deployment_RunScreen.md)

## Open questions

None recorded.
