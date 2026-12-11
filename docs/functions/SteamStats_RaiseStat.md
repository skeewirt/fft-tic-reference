# SteamStats_RaiseStat

- **Address:** `0x14009FE18`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void SteamStats_RaiseStat(SteamStats *self, const char *name, int value)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes a Steam user stat, never lowering it.

## Behavior

- V: when the stats object is ready and its flag +80 bit 2 is set: ISteamUserStats GetStat (interface slot +16) reads the current value; when it is at least the new value nothing happens; otherwise SetStat (slot +32) writes the new value. Failures report error 0x960B0003.

## Referenced by

- Called by: [TelemetrySteam_PushStats](TelemetrySteam_PushStats.md)

## Notes

Name is ours (IDB: sub_14009FE18).

## Open questions

None recorded.
