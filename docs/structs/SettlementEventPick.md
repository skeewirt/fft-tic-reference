# SettlementEventPick

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 10 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the SettlementEventPicks table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="mode"></a>`0x0` | mode | `uint8` | V | kept in dword_140D4C944 and written to event variable 51 just before the settlement event runs (105..114 in stock); the one other reader of that variable uses it as a map location with a guard of 47, so what it names is not settled |
| <a id="tag"></a>`0x1` | tag | `uint8` | V | written to event variable 53 |
| <a id="choices"></a>`0x2` | choices | `bytes[8]` | V | eight candidate values; one is picked at random (index = top three bits of a 15-bit random) and written to event variable 50 |

## Referenced by

- Described by tables: [SettlementEventPicks](../tables/SettlementEventPicks.md)

## Open questions

None recorded.
