# EffectKindRecords

- **Kind:** table
- **Area:** [Battle](../areas/battle.md)
- **Storage:** Executable
- **Address:** `0x140682FF0`
- **Rows:** 22 rows of 4 bytes
- **Keyed by:** effect kind id 0..21
- **Read by:** [EffectFlash_Start](../functions/EffectFlash_Start.md), [EffectPalette_Step](../functions/EffectPalette_Step.md)
- **Row layout:** [EffectKindRecordsRow](../structs/EffectKindRecordsRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row per effect kind: the sequence handler kind that runs it and a parameter word. Verdict: designer-data.

## Behavior

- V: the first byte is copied into the high byte of a new sequence entry, which EffectSequence_Run later uses as the handler index (the creators EffectSequence_Add, EffectSequence_AddProjectile and EffectSequence_AddWeaponHit; the effect kind is not bounded against the 22 rows)
- V (seen live 2026-12-05): a sword strike of the party and an enemy strike each queued effect kind 7 (EffectSequence_AddWeaponHit), so the sequence kind of row 7 ran at their hits
- V: EffectFlash_Start and EffectPalette_Step read the word at +2 (word at 0x140682FF2 + 4 * kind)

## Referenced by

- Observed behaviours: [ExeTablesReadThroughImageRelativeDisplacements](../behaviors/ExeTablesReadThroughImageRelativeDisplacements.md)

## Notes

Our names. Tags: V layout, V kind byte use, V param use.

## Open questions

- ?: what the 22 kinds are in play
- ?: how the high byte of the parameter word is used for the stock values 0x800..0xC02
