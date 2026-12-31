# Battle_EndWithResult

- **Address:** `0x1402077BC`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t Battle_EndWithResult(int64_t unused, int result)`
- **Callers:** SceneEnd_Apply, sub_140210AF0
- **Callees:** None

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Stores how battle main is to end and puts the battle state that leads there.

## Behavior

- V: stores the result in dword_140D3A848; the battle state becomes 94 for result 1, 96 for 5, 95 for 8, else 59.
- V: result 8 (state 95) is the way back to the world map, 6 the retry with a new formation, 7 the retry from the start.
- V: the battle's System Menu leaves through the battle states 78 to 81 (its answers 1 to 4; sub_14020871C, sub_14020AFA4): dword 0x140D3A83C = 0, the qword behind g_ScreenFadeMode = 1 (the fade), the state, and the state's own dword (0x142FF9F08, F0C, F10, F14) = 0.
- V (seen live 2026-12-31): state 80 is the way back to the world map; it leaves the battle from the placing of the units (state 83) too.

## Referenced by

- Called by: [SceneEnd_Apply](SceneEnd_Apply.md)

## Open questions

None recorded.
