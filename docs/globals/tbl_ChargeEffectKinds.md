# tbl_ChargeEffectKinds

- **Kind:** global
- **Address:** `0x140682B98`
- **Type:** `battle effects`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

uint8[14]: per ability charge type (g_AbilityAnim byte 0), the effect kind Effect_SelectForAbility queues as an effect starts (0 = none; stock 1 -> 2, the screen flash; 2 -> 5, the ring). The game reads it for charge types up to 18: 14..18 fall into the words that follow (read by sub_1402F8684)

## Open questions

None recorded.
