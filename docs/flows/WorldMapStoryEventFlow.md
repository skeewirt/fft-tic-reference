# WorldMapStoryEventFlow

- **Kind:** flow
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How the world map starts a story event and what its scene plays. A location's settlement conditions (nxd EnhancedWorldEvent, opcode 25) answer an event number and a wipe kind; the game loads that number as a scene (its exe.event.scenario_setup record: map, music, unit entry, deployment), and the scene's chain of trigger rows (nxd EnhancedBattleEvent, the record's key) picks the event that plays. The world event number itself is a stub.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 ask"></a>1 ask | [SettlementEvent_EvaluateConditions](../functions/SettlementEvent_EvaluateConditions.md) | V | Mask 8: an opcode-25 row whose conditions hold sets result bits 9 and the values dword_140D493CC[0] = the event, dword_140D493D0 = the wipe kind; event 580 is ignored by every caller. Asked by the walk at each location it reaches, by the footer (WorldMap_GuideKeyForCursor) and by the travel command (WorldMap_TravelOrStartEvent). |
| <a id="2 start"></a>2 start | [WorldEvent_StartFromResult](../functions/WorldEvent_StartFromResult.md) | V | From the walk (or WorldMap_StartEventHere from Progress Story): g_ContinuousBattleFlag = 1, event variable 39 = the event, the screen wipe of the answered kind (ClassicMenu_PushScreenWipe). |
| <a id="3 scene"></a>3 scene | [ScenarioSetup_ApplyRecord](../functions/ScenarioSetup_ApplyRecord.md) | V | The scene of event variable 39 loads from its scenario setup record: the map, the weather, the music, the unit entry (scene variable 50), the deployment areas (53 / 54, 0 = none) and the chain key (enhanced_battle_event); it sets scene variable 509. |
| <a id="4 chain"></a>4 chain | [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md) | I | At the scene's first check the chain's rows run: the stock world events' chains start with 'scene variable 509 == 1 -> event N' (opcode 1 then 25), so the event that plays is the chain's, and later rows pick follow-ups by story variables (event 250 -> 251, then 252 or 253 by the choice in 157). |
| <a id="5 end"></a>5 end | [g_BattleMapWords](../globals/g_BattleMapWords.md) | I | Seen live: when the played event's scenario record has byte +20 = 0x80 (the per-event word's bit 15) and no link (bytes 18 / 19 = 0), the scene ends on the world map after it; with byte +20 = 0 and no follow-up row the scene's units start fighting. Scenario_CheckBattleRecord reads the same byte at the scene's exit (a 30-frame fade); the code that decides between the two was not found. |

## Behavior

- V (read 2026-12-08): all 63 events the stock opcode-25 rows name are three-instruction stubs (StartScreenFade 2, WaitFrames 30, End), and every one has a scenario record with a chain key.
- V (census of the 63 rows, 2026-12-08): wipe kind 1 on all 30 rows whose scene chain reaches an event with a deployment area; kind 2 on the other 26 and on 7 rows whose chain reaches one too.
- V (seen live 2026-12-08, a world scene started at Dorter whose scenario record has Dorter's map 31, unit entry 298, no deployment area and no link): with a chain of one row of condition 0 no event played and the record's units started taking turns as in a battle; with the chain 'scene variable 509 == 1 -> event N' event N played; then, with byte +20 = 0 the scene turned into the same fight, with 0x80 it ended on the world map at Dorter.
- V (seen live 2026-12-08): a world scene started under event 600 or 601, whose stock records (map 103, unit entry 550, deployment areas 340 / 341, chain key 0) are leftovers past the last script (499), crashed the game: entry 550 has no EntryNo row and SortieConfirm_GetRow (kind 3) read through the missing row (Deployment_Start, the deployment's unit list, from the battle frame update).
- V (seen live 2026-12-08): event 250's chain (key 79, 'variable 509 == 1 -> event 251') started 251 at Dorter: scene variable 39 read 251 during the scene.
- I: the scene starts on a black screen; the stub's StartScreenFade 2 and the played event's own instructions bring the map in.

## Open questions

? which code turns the played event's byte +20 / word bit 15 into the end of the scene (Scenario_CheckBattleRecord only fades on it); ? whether the stub's own three instructions run before the chain's event.
