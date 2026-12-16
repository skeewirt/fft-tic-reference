# SceneLight_SetLights

- **Address:** `0x140249F58`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `unsigned short SceneLight_SetLights(short *colours, short *directions)`
- **Callers:** MapBlock_RunCommand
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sets the three running lights of the scene.

## Behavior

- V: colours are nine 16-bit numbers by channel: red of lights 1, 2 and 3, then green, then blue; 4096 = 1.
- V: directions are nine 16-bit numbers by light: x, y, z of light 1, then 2, then 3; 4096 = 1.
- V (tested live 2026-12-16): a direction points to where the light comes from, in the model's own axes (x, y downward, z = the tiles' y): 0, -4096, 0 lights what faces up, 0, 0, -4096 what faces the low y side.
- V: a second copy of both goes to dword_142FF9D20 (+8 and +72), which the thunder flash puts back when it ends.

## Open questions

None recorded.
