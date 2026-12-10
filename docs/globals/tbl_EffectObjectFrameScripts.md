# tbl_EffectObjectFrameScripts

- **Kind:** global
- **Address:** `0x1407B07C0`
- **Type:** `int16[17] + scripts`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Frame scripts of the battle effect sprites: a word offset per script (from the table start), then at each a word count and (frame << 8 | wait) words; spawn group byte +0 picks one (EffectSprites_Spawn, EffectObject_Step).

## Open questions

None recorded.
