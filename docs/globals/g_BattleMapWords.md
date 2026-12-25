# g_BattleMapWords

- **Kind:** global
- **Address:** `0x140D3F950`
- **Area:** [Battle](../areas/battle.md)
- **Type:** `uint16[]`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What follows each event when it ends (887 words; the name is older than that reading, they are not words about maps): one word per story event number, built by ScenarioSetup_ApplyRecord from the scenario setup records at every scene start; the battle message, skip and event code read it by scene variable 39. The battle capture keeps all 887 words.

## Behavior

- V: readers index it as g_BattleMapWords[SceneVar(39)] with no bound; the builder writes words[event number of the record] (not the row number).
- V: word = record byte +18 + (byte +19 << 10), OR byte +20 << 8. It says what follows the event when it ends: bits 0..7 and 10..11 = the number of the next event, bits 8, 9, 12..15 = what follows (tested with 0F300h, bit 15 also as the sign): 0 the battle goes on, 0x8000 the world map, 0x8100 the scene of the next event, 0x8200 Game Over, 0x8300 unused in the stock records.
- V: in the stock records 0x81 always names an event (65), 0x80 names one in 21 of 144, 0x00 in 15 of 484, 0x82 in none of 20.
- V: after the records the builder sets words 401 = 0, 402 = 8000h, 403 = 0, and words 400 and 404 = 8000h when scene variable 510 is set, else 8200h; the battle message dispatch picks events 400..402 as its index.

## Referenced by

- Appears in flows: [BattleEventStartFlow](../flows/BattleEventStartFlow.md), [WorldMapStoryEventFlow](../flows/WorldMapStoryEventFlow.md)
- Read by: [BattleTurn_EndEventCheck](../functions/BattleTurn_EndEventCheck.md), [BattleTurn_EventCheck](../functions/BattleTurn_EventCheck.md)

## Open questions

None recorded.
