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

## Referenced by

- Called by: [SceneEnd_Apply](SceneEnd_Apply.md)

## Open questions

None recorded.
