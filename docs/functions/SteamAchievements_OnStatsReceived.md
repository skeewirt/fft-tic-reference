# SteamAchievements_OnStatsReceived

- **Address:** `0x1400ABCD0`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SteamAchievements_OnStatsReceived(SteamAchievements *self, UserStatsReceived *event)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Steam's stats-received callback: reads which achievements are unlocked.

## Behavior

- V: for this game's event with result 1: ISteamUserStats GetAchievement (slot +48) for every list entry, setting or clearing bit (platform id) of the unlocked set at +96; then sets flag +88 bit 2. Any other result sets bit 1 and reports error 0x960A0003.

## Notes

Name is ours (IDB: sub_1400ABCD0).

## Open questions

None recorded.
