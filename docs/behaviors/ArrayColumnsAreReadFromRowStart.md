# ArrayColumnsAreReadFromRowStart

- **Kind:** observed behaviour
- **Scope:** engine (nxd table access)
- **Area:** [Data access](../areas/data.md)
- **Affects:** [ContinuousBattle_PickRow](../functions/ContinuousBattle_PickRow.md), [EventIdDatabase_Build](../functions/EventIdDatabase_Build.md), [SortieConfirmWindow_Fill](../functions/SortieConfirmWindow_Fill.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A list column is stored as an offset dword and a count dword; the code reads the elements at the row start plus the offset, not at the field's own position.

## Behavior

- V: seen in the readers of ContinuousSortieConfirm button_texts (0x14014F78B), ScenarioId event_ids (0x1401DC475) and SortieConfirm button_texts (0x140144F14): address = row start + the offset dword, count = the next dword.

## Open questions

None recorded.
