# TelemetryDb_FindEventDefinition

- **Address:** `0x14009EB68`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `void *TelemetryDb_FindEventDefinition(TelemetryDatabase *db, int key)`
- **Callers:** not recorded
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds an event definition by key in the database's event-definition table (db +104); returns the record or null.

## Behavior

- V: FNV-1a hash of the 4 key bytes, bucket walk of the unordered map whose list head is db +128 and mask db +176.

## Referenced by

- Called by: [TelemetryDb_BuildStats](TelemetryDb_BuildStats.md)

## Notes

Name is ours (IDB: sub_14009EB68).

## Open questions

None recorded.
