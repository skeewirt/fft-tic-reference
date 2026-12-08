# DirectFireSkipsTheNearTiles

- **Kind:** observed behaviour
- **Scope:** engine (attack range of guns, crossbows, harps and books)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleRange_ClearWithin2](../functions/BattleRange_ClearWithin2.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A direct-fire weapon's range leaves out every tile within 2 of the attacker.

## Behavior

- V: BattleRange_ClearWithin2 clears both layers (+0 and +0x500) of each range cell whose distance from the attacker is at most 2 (cmp eax, 2; jg at 0x14027EBA3).

## Open questions

None recorded.
