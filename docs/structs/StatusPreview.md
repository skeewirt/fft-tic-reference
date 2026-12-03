# StatusPreview

- **Kind:** structure
- **Area:** [Job data](../areas/job-data.md)
- **Size:** 1588 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The Status screen's command preview: 16 ability rows of one command, the command's own row, the job record and the row count; built on the caller's stack and copied into the job command window.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="rows"></a>+0 | rows | `AbilityRow[16]` | V | The command's action rows (StatusPreview_FillAbilityRows writes row k at +88 x k with no bound). |
| <a id="command"></a>+1408 | command | `AbilityRow (80 bytes used)` | V | The command's own row (key kind 1); its id at +1472 tells JobCommandList_SetRecord to show the detail. |
| <a id="job"></a>+1488 | job | `JobRecord` | V | Filled by JobRecord_FromJobId for the job the command belongs to. |
| <a id="count"></a>+1580 | count | `int8` | V | The number of rows; JobCommandList_SetRecord copies that many and gives it to the list gadget. |

## Open questions

? the bytes +1581 .. +1587.
