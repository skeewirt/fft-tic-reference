# SteamAchievements_CheckMaster

- **Address:** `0x1400AB9BC`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SteamAchievements_CheckMaster(void)`
- **Callers:** not recorded
- **Callees:** SteamAchievements_Unlock

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Unlocks platform achievement 0 once every required achievement is unlocked.

## Behavior

- V: when the Steam stats are in (+88 bit 2) and bit 0 of the unlocked set is clear: ANDs the unlocked set (+96) with the required set (+224); when the 128-byte result equals the set it is compared with (I: the required set; the compared pointer is a register the decompilation does not name), unlocks achievement 0 (SteamAchievements_Unlock) and sets bit 0.

## State touched

- Calls: [SteamAchievements_Unlock](SteamAchievements_Unlock.md)

## Notes

Name is ours (IDB: sub_1400AB9BC).

## Open questions

None recorded.
