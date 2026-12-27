# PanzerText_Open

- **Address:** `0x1401DA7A4`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void *PanzerText_Open(Manager *m, int scionKey)`
- **Callers:** ScenarioText_Load
- **Callees:** Resource_FindOrOpen

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Reuses or creates a 72-byte text resource and opens the file named by a ScionFiles row.

## Behavior

- V: id +40; the file is the string of ScionFiles (table 169) row, +4, opened with Resource_FindOrOpen.
- V: a missing row gives the empty string at 0x1406F9FA0.

## State touched

- Calls: [Resource_FindOrOpen](Resource_FindOrOpen.md)

## Referenced by

- Appears in flows: [ScenarioTextLoadForEvent](../flows/ScenarioTextLoadForEvent.md)
- Called by: [BraveStoryVoice_OpenLine](BraveStoryVoice_OpenLine.md), [MovieSubtitles_Step](MovieSubtitles_Step.md), [PanzerLabel_Open](PanzerLabel_Open.md), [ScenarioText_Load](ScenarioText_Load.md), [Tavern_Open](Tavern_Open.md)
- Reads file formats: [PanzerTextFile](../formats/PanzerTextFile.md)

## Open questions

None recorded.
