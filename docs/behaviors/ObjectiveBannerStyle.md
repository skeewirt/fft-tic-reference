# ObjectiveBannerStyle

- **Kind:** observed behaviour
- **Scope:** engine (BattleObjective table)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [BattleObjective_GetText](../functions/BattleObjective_GetText.md), [ObjectiveBanner_SetText](../functions/ObjectiveBanner_SetText.md), [ObjectiveBanner_ShowText](../functions/ObjectiveBanner_ShowText.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The boss_banner column of a BattleObjective row chooses the banner animation: only the value 1 selects 'Boss'.

## Behavior

- V: the value travels row to banner object (+104) to the state choice; every other value plays 'Normal'.
- V: callers that only want the text (the other two readers of BattleObjective_GetText) drop the value.

## Open questions

? which objective rows are boss fights in play (every stock row holds 0).
