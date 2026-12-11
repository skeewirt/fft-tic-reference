# SteamAchievements_Unlock

- **Address:** `0x1400ABC20`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SteamAchievements_Unlock(SteamAchievements *self, int platform_id)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Unlocks one Steam achievement by platform id.

## Behavior

- V: finds the list entry with that platform id and calls ISteamUserStats SetAchievement (slot +56) with its API name, then calls sub_14009FDC4 on the Steam stats object; reports errors 0x960A0001 / 0x960A0003.

## Referenced by

- Called by: [SteamAchievements_CheckMaster](SteamAchievements_CheckMaster.md)

## Notes

Name is ours (IDB: sub_1400ABC20).

## Open questions

None recorded.
