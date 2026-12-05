# BattleDisplayProgramRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 64 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One battle display program.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="task"></a>`0x0` | task | `pointer[4]` | V | the four task functions (-1 = none) |
| <a id="slot"></a>`0x20` | slot | `uint32[4]` | V | the scene task slot of each task (stock 10, 11, 12, 13) |
| <a id="tag"></a>`0x30` | tag | `uint32[4]` | V | the tag written into each task's block |

## Referenced by

- Described by tables: [BattleDisplayPrograms](../tables/BattleDisplayPrograms.md)

## Open questions

None recorded.
