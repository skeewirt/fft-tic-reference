# EventBalloonRecord

- **Kind:** structure
- **Area:** [Event system](../areas/event-system.md)
- **Size:** 1592 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

One event balloon as EventMessage_ShowBalloon types it: records from +16 of the block at qword_143CD9E20, one for each of the two sides and number 2 for the box with no portrait.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="display"></a>`0x0` | display | `char[520]` | V | the text given to the window: the typed part, then the rest wrapped in <invisible> |
| <a id="line"></a>`0x208` | line | `char[520]` | V | the line; the copy is capped at 519 bytes |
| <a id="speaker"></a>`0x420` | speaker | `char[520]` | V | the speaker text, from <speaker="..."> |
| <a id="typed"></a>`0x618` | typed | `int32` | V | bytes of the line typed so far |
| <a id="length"></a>`0x620` | length | `int32` | V | length of the line |
| <a id="first_option"></a>`0x628` | first_option | `int32` | V | first option line of a choice |
| <a id="last_option"></a>`0x62C` | last_option | `int32` | V | last option line of a choice |
| <a id="is_choice"></a>`0x630` | is_choice | `uint8` | V | the line is a choice |
| <a id="has_speaker"></a>`0x631` | has_speaker | `uint8` | V | a speaker text was given |

## Open questions

None recorded.
