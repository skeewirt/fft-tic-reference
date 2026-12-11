# TelemetrySteam_PushStats

- **Address:** `0x14009F988`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void TelemetrySteam_PushStats(PlatformImplementSteam *self, StatKeyList *changed)`
- **Callers:** not recorded
- **Callees:** SteamStats_RaiseStat

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Sends changed telemetry stats to Steam by name.

## Behavior

- V: for each changed stat key: finds the stat in the database (qword_143CD9C58 +712..+736), asks the accessor (db +776, slot +200; a shared stub that returns true in this build) whether to send it, asks it for the stat's name (slot +192, the TelemetryStat name column) and calls SteamStats_RaiseStat with the name and the record's value.
- V: when the Steam layer is not ready it reports error 0x960B0001 (sub_140026BD4) instead.
- V (seen live 2026-12-11): the name getter 0x1400E1190 was called once during world-map play.

## State touched

- Calls: [SteamStats_RaiseStat](SteamStats_RaiseStat.md)

## Notes

Name is ours (IDB: sub_14009F988); slot 12 of the vtable of the engine's Steam platform implementation (0x140700620). The name getter 0x1400E1190 is reached through the accessor's vtable slot +192, so it is no direct callee.

## Open questions

None recorded.
