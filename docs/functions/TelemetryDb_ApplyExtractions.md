# TelemetryDb_ApplyExtractions

- **Address:** `0x1400A2CD8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `bool TelemetryDb_ApplyExtractions(StatState *stats, TelemetryEvent *event, ListenerList *listeners)`
- **Callers:** not recorded
- **Callees:** TelemetryStat_Update, sub_1400A330C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Applies the stat extractions filed under a fired event's definition: compares, then updates the stat.

## Behavior

- V: for each extraction of the event's definition (the ordered table at database +384): reads the event's value of the extraction's first property (sub_1400A330C) and compares it with match_value by the extraction's comparison (record +0x2C: 1 ==, 2 !=, 3 <, 4 <=, 5 >, 6 >=, DataTelemetryProperty slots +24..+64); kinds must match.
- V: when it holds, takes the event's value of the second property and calls TelemetryStat_Update with the stat's update_mode (definition +8), its current value and its two limits (definition +0x28 min_value, +0x20 max_value); on a change every listener is told the stat key.

## State touched

- Calls: [TelemetryStat_Update](TelemetryStat_Update.md)

## Notes

Name is ours (IDB: sub_1400A2CD8).

## Open questions

None recorded.
