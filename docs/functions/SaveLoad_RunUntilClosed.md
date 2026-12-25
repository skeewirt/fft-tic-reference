# SaveLoad_RunUntilClosed

- **Address:** `0x1401DDD2C`
- **Area:** [Save data](../areas/save-data.md)
- **Prototype:** `char SaveLoad_RunUntilClosed(int64_t unused, uint8_t load, int situation, uint8_t fade)`
- **Callers:** ContinuousConfirm_OnUpdate, OpeningMenu_Task, sub_1402083B4, sub_14020E394
- **Callees:** UIState_BeginTransition, UISaveLoad_Open

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the save list or the load list and runs frames until it is closed.

## Behavior

- V: the second argument chooses the load list (not 0) or the save list (0), which takes the situation.
- V: a fade argument that is not 0 requests transition 9 first and waits for it.
- V: returns byte +102 of the global work record (1 = a load was confirmed).
- V: callers pass situation 1 between battles and 5 after the ending.

## State touched

- Calls: [UIState_BeginTransition](UIState_BeginTransition.md), [UISaveLoad_Open](UISaveLoad_Open.md)

## Open questions

None recorded.
