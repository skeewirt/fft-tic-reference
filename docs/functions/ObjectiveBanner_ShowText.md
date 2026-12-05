# ObjectiveBanner_ShowText

- **Address:** `0x140140910`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char ObjectiveBanner_ShowText(void *banner)`
- **Callers:** BattleStart_ObjectiveTask
- **Callees:** GUINode_PlayState

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Shows the objective banner's text in the style the objective asked for.

## Behavior

- V: on the node at +48: byte +416 = 1; plays 'ShowText'; then plays 'Boss' when the style dword at +104 is 1, else 'Normal'.

## State touched

- Calls: [GUINode_PlayState](GUINode_PlayState.md)

## Referenced by

- Appears in flows: [ObjectiveBannerAnnounce](../flows/ObjectiveBannerAnnounce.md)
- Called by: [BattleStart_ObjectiveTask](BattleStart_ObjectiveTask.md)
- Observed behaviours: [ObjectiveBannerStyle](../behaviors/ObjectiveBannerStyle.md)

## Notes

Only the value 1 selects 'Boss'.

## Open questions

None recorded.
