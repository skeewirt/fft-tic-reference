# MapBlock_ResetScene

- **Address:** `0x14024BD34`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `long MapBlock_ResetScene(void)`
- **Callers:** MapBlock_LoadTask
- **Callees:** EventCmd_Weather

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Clears the scene of the last battle map before a new one is loaded.

## Behavior

- V: turns the weather off (EventCmd_Weather with 84), empties the block's tables, the layers and the polygon counts.
- V: every textured face's flag word becomes -32767 (bits 15 and 0: lit, hidden from no view), every plain face's 0, every face's tile word -2 (none); the colour of unlit faces becomes 128, 128, 128.

## State touched

- Calls: [EventCmd_Weather](EventCmd_Weather.md)

## Open questions

None recorded.
