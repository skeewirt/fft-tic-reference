# ActionResultSummary

- **Kind:** structure
- **Area:** [Battle](../areas/battle.md)
- **Size:** 38 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

What one strike of an action did, kept in the acting unit's drawing object at +0x1A8: the units it works on and what the scene needs to show it. BattleAct_BuildResult writes it.

## Fields

| Offset | Field | Type | Conf | Meaning | Written by | Read by |
|---|---|---|---|---|---|---|
| <a id="actor"></a>`0x0` | actor | `uint8` | V | The acting unit's battle slot. |  |  |
| <a id="target_count"></a>`0x1` | target_count | `uint8` | V | Number of units in the list. | [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md) |  |
| <a id="targets"></a>`0x2` | targets | `uint8[16]` | V | Battle slots; 0xFF behind the last one when there are fewer than 16. | [BattleAct_BuildResult](../functions/BattleAct_BuildResult.md) | [Ai_SimulateActionOnTargets](../functions/Ai_SimulateActionOnTargets.md) |
| <a id="followup"></a>`0x12` | followup | `uint8` | V | 1 with the ability word 512 (an action without an ability of its own). |  |  |
| <a id="ability"></a>`0x14` | ability | `uint16` | V | The ability word that chooses the effect. |  |  |
| <a id="own_ability_word"></a>`0x17` | own_ability_word | `uint8` | V | 1 when the word at +0x14 is not the request's (a weapon's spell or 512). |  |  |
| <a id="more_strikes"></a>`0x18` | more_strikes | `uint8` | V | 1 while another strike follows. |  |  |
| <a id="strike"></a>`0x19` | strike | `uint8` | V | The strike's number. |  |  |
| <a id="second_ability"></a>`0x1A` | second_ability | `uint16` | V | A second ability word. |  |  |
| <a id="tile"></a>`0x1C` | tile | `uint8[3]` | V | The tile aimed at. |  |  |
| <a id="item"></a>`0x20` | item | `uint16` | V | The item used. |  |  |
| <a id="reaction"></a>`0x22` | reaction | `uint16` | V | The reaction's word. |  |  |

## Behavior

- V: most readers take the count and copy that many slots to lists of 16 on their stacks (SceneUnit_BuildStrikeRecord, BattleAct_SetupEffect, BattleAct_EndStep). Ai_SimulateActionOnTargets goes to the byte 0xFF instead.
- V: a battle capture copies it with the drawing object.

## Referenced by

- Observed behaviours: [CodeThatGoesOverAnActionsTargetsWorksWithSixteen](../behaviors/CodeThatGoesOverAnActionsTargetsWorksWithSixteen.md)

## Open questions

? the bytes +0x13, +0x16, +0x24 and +0x25 in full.
