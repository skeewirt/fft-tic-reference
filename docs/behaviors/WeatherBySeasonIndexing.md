# WeatherBySeasonIndexing

- **Kind:** observed behaviour
- **Scope:** engine (weather table, 56 bytes)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [WorldWeather_Update](../functions/WorldWeather_Update.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

How WorldWeather_Update indexes its table: boundaries at +48, season picks, adjustments in a 4 x 10 block.

## Behavior

- V: loop i = 0..3 compares the month (scene variable 46) and day (47) with the bytes at +48 + i (month) and +52 + i (day); the number of boundaries passed (0..4) indexes the bytes +0..+4.
- V: the adjustment byte is +8 + 10 x season + (10 x (rand & 0x7FFF)) >> 15, i.e. +8..+47. Bytes +5..+7 are read by nothing; no data pointer reaches the table.

## Open questions

None recorded.
