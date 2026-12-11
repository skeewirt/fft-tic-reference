# SteamAchievements_Build

- **Address:** `0x1400AB334`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int SteamAchievements_Build(SteamAchievements *self)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Builds the Steam achievement list: one 24-byte entry per achievement with a platform id.

## Behavior

- V: through the achievement accessor (qword_143CD9C98 +16): lists every achievement, keeps those whose platform_achievement_id (slot +40) is >= 0; entry = {platform id, API name (id_text, slot +24), byte = (telemetry_achievement != 0, slot +96)}; hands the list to the platform object (self +40, slot +64).

## Notes

Name is ours (IDB: sub_1400AB334).

## Open questions

None recorded.
