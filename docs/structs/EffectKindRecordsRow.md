# EffectKindRecordsRow

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 4 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the EffectKindRecords table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="sequence_kind"></a>`0x0` | sequence_kind | `uint8` | V | handler kind of the sequence entry (0..22) |
| <a id="pad"></a>`0x1` | pad | `uint8` | V | zero in every row; no code reads it |
| <a id="param"></a>`0x2` | param | `uint16` | V | profile index: the whole word indexes the 7-byte rows of EffectFlashProfiles in EffectFlash_Start (no bounds check); the low byte indexes the sub-effect pointer table in EffectModel_Draw; the item-flight path compares it with 0, 1 and 0xFFFF (none). Stock values 0, 1, 0x800, 0x801, 0xC02, 0xFFFF |

## Referenced by

- Described by tables: [EffectKindRecords](../tables/EffectKindRecords.md)

## Open questions

None recorded.
