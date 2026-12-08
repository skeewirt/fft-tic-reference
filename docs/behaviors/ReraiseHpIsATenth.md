# ReraiseHpIsATenth

- **Kind:** observed behaviour
- **Scope:** engine (status 18, Reraise)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BTurn_OnTurnStartStatus](../functions/BTurn_OnTurnStartStatus.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A KO'd unit with Reraise gets up with max HP / 10, at least 1.

## Behavior

- V: BTurn_OnTurnStartStatus (0x14030FA1F..0x14030FA3C), for a unit whose +0x61 & 0x30 is KO alone and +0x63 has Reraise: the heal word +8 of the turn result = max HP x 0xCCCCCCCD >> 35 (max HP / 10), 1 when that is 0.

## Open questions

None recorded.
