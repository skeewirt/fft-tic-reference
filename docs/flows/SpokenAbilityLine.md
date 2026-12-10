# SpokenAbilityLine

- **Kind:** flow
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a unit speaks a line when it starts an ability: from the action start to the balloon and voice.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 test"></a>1 test | [BattleMsg_AnnounceAction](../functions/BattleMsg_AnnounceAction.md) | V | Before the action-name banner, for an ability id below 368 and when the unit's status tests pass, VoicePattern_HasSpellMessage is asked; a non-zero answer stores the ability in g_BattleLineAbility and sends battle message kind 5. |
| <a id="2 task"></a>2 task | [sub_140233588](../functions/sub_140233588.md) | V | The scene task started for kind 5 finds the unit, asks VoicePattern_HasSpellMessage again and stops when it is 0. |
| <a id="3 row"></a>3 row | [SpellMessage_Find](../functions/SpellMessage_Find.md) | V | Finds the SpellMessage row of (pattern, ability). |
| <a id="4 label"></a>4 label | [PanzerLabel_Open](../functions/PanzerLabel_Open.md) | V | Opens the row's ScionLabels label: text and voice. |
| <a id="5 show"></a>5 show | [sub_140233588](../functions/sub_140233588.md) | V | Shows the balloon with the unit's display name and the line; the event message task runs it. |

## Referenced by

- Observed behaviours: [SpellLineByVoicePattern](../behaviors/SpellLineByVoicePattern.md)

## Open questions

None recorded.
