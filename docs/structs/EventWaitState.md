# EventWaitState

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The record at qword_143CD9DF8 that event instruction 0x7E reads for variable 87; only these fields were read.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="frames"></a>`0x10` | frames | `uint32` | V | sub_140210AF0 adds 1 per pass unless byte +20 is set, so it counts frames; 0xBE on variable 87 zeroes it |
| <a id="hold"></a>`0x14` | hold | `uint8` | V | while set the counter stands; the balloon holds it during its setup |
| <a id="balloon_advanced"></a>`0x15` | balloon_advanced | `uint8` | V | set when a balloon advances a page or closes; 0x7E on variable 87 clears it |

## Referenced by

- Global instances: [g_EventWaitState](../globals/g_EventWaitState.md)

## Open questions

None recorded.
