# PoseCodeFlag

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 1 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One row of the EventPoseCodeFlags table.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="value"></a>`0x0` | value | `uint8` | V | portrait cell that replaces the face code (row = value / 60, column = value % 60 on the portrait page); rows 63..82 hold a permutation of 62..81, rows 0..62 are never read |

## Referenced by

- Described by tables: [EventPoseCodeFlags](../tables/EventPoseCodeFlags.md)

## Open questions

None recorded.
