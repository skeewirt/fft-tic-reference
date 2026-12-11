# TelemetryAchievements_OnStatChanged

- **Address:** `0x1400ABE44`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetryAchievements_OnStatChanged(AchievementSync *self, int stat, ...)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

When a stat changes, unlocks the achievements it drives whose condition now holds.

## Behavior

- V: lists the achievements whose telemetry_stat (+0x24) is the stat (achievement accessor slot +16); for each, gets platform_achievement_id (slot +40) and, when the platform object accepts it (Application +426344, slot +72), the comparison (+0x28, slot +48) and quantity_text parsed as a number (slots +72 / +80 / +88 by the stat's kind).
- V: compares the stat's current value with the quantity (3 <, 4 <=, 5 >, 6 >=) and unlocks the achievement when it holds.
- V (seen live 2026-12-11): the lister (0x1400E13D8) and the platform-id getter (0x1400E16CC) each ran once during world-map play.

## Notes

Name is ours (IDB: sub_1400ABE44). The accessor at self +16 is the telemetry manager's achievement accessor; the row offsets and the getters 0x1400E13D8 / 0x1400E16CC are reached through its vtable slots, so they are no direct reads or callees.

## Open questions

None recorded.
