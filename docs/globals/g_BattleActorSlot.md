# g_BattleActorSlot

- **Kind:** global
- **Address:** `0x14186AFF4`
- **Type:** `battle`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

int32: the slot of the turn's acting unit, written per action by sub_14030D740 and by BattleAction_BuildReaction; BattleAction_ReleaseCharged skips that slot when it looks for a pending reaction. Seen live 2026-12-01: it still held the turn's unit (16) while a counter-strike against that unit resolved

## Open questions

None recorded.
