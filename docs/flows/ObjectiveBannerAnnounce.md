# ObjectiveBannerAnnounce

- **Kind:** flow
- **Area:** [Battle](../areas/battle.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How a battle objective is announced at the start of a battle: from the BattleObjective row to the banner's style.

## Steps

| Step | Where | Conf | What happens |
|---|---|---|---|
| <a id="1 fetch"></a>1 fetch | [BattleObjective_GetText](../functions/BattleObjective_GetText.md) | V | Row of table 47: name and boss_banner. |
| <a id="2 set"></a>2 set | [ObjectiveBanner_SetText](../functions/ObjectiveBanner_SetText.md) | V | The name goes to the banner's text; the style is stored in the banner object. |
| <a id="3 show"></a>3 show | [ObjectiveBanner_ShowText](../functions/ObjectiveBanner_ShowText.md) | V | Plays 'ShowText', then 'Boss' when the style is 1, else 'Normal'. |
| <a id="4 reset"></a>4 reset | [ObjectiveBanner_Reset](../functions/ObjectiveBanner_Reset.md) | V | Clears the style and stops the banner's states when it is dismissed. |

## Behavior

- V: BattleStart_ObjectiveTask runs steps 1 to 3 with a 60-frame wait between the fill and the show.

## Open questions

None recorded.
