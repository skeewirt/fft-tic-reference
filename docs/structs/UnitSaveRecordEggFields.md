# UnitSaveRecordEggFields

- **Kind:** structure
- **Area:** [Unit data](../areas/unit-data.md)
- **Size:** 600 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The save record bytes that make a monster an egg (g_UnitSaveData, 600 bytes per record).

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="flags"></a>`0x4` | flags | `uint8` | V | Bit 2 (0x04) = the unit is an egg; on hatching it becomes 0x20. |
| <a id="egg_days"></a>`0x5` | egg_days | `uint8` | V | The low nibble = the countdown to hatching (decremented once per calendar step); the whole byte starts as 17 x n (1 when above 365). On hatching the word at +5 takes the birthday from event variables 46 / 47. |

## Behavior

- V: Party_EggUpkeep counts the nibble down and hatches at 0; a new egg takes n = rng % hatch_days_max + 1 (at least 2).

## Referenced by

- Observed behaviours: [EggsAreCountedDownAndLaidOncePerCalendarStep](../behaviors/EggsAreCountedDownAndLaidOncePerCalendarStep.md)

## Notes

Offsets are decimal.

## Open questions

None recorded.
