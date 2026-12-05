# ObjectiveBanner_SetText

- **Address:** `0x1401409C8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void ObjectiveBanner_SetText(void *banner, unsigned objective)`
- **Callers:** BattleStart_ObjectiveTask
- **Callees:** BattleObjective_GetText

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Puts a battle objective's name into the objective banner and keeps its style.

## Behavior

- V: the banner object is [[qword_143CD9DA8 + 16] + 144] + 64; node 'ObjectiveContents', text part 'TextObjective' = BattleObjective_GetText(objective, banner + 104); the style dword at +104 is cleared first and BattleObjective_GetText writes it.

## State touched

- Calls: [BattleObjective_GetText](BattleObjective_GetText.md)

## Referenced by

- Appears in flows: [ObjectiveBannerAnnounce](../flows/ObjectiveBannerAnnounce.md)
- Called by: [BattleStart_ObjectiveTask](BattleStart_ObjectiveTask.md)
- Observed behaviours: [ObjectiveBannerStyle](../behaviors/ObjectiveBannerStyle.md)

## Notes

Name is ours.

## Open questions

None recorded.
