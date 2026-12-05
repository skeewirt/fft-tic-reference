# EventWindowCommandWords

- **Kind:** registry
- **Area:** [Event system](../areas/event-system.md)
- **Resolved by:** [EventText_ParseCommands](../functions/EventText_ParseCommands.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The eight command words of the event window text (exe.ui.event_command_names): the index of a word is its meaning.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="forced"></a>0 | `forced` |  | V | Recorded as {offset, value, 0}. |
| <a id="crwait"></a>1 | `crwait` |  | V | Recorded. |
| <a id="cursor"></a>2 | `cursor` |  | V | Sets window flag bits 0 and 1 and is also recorded. |
| <a id="cursorend"></a>3 | `cursorend` |  | V | Clears flag bit 1 of the window (+176); while bit 1 is set every other tag is dropped. |
| <a id="noset"></a>4 | `noset` |  | V | Recorded. |
| <a id="valset"></a>5 | `valset` |  | V | Recorded. |
| <a id="time"></a>6 | `time` |  | V | Recorded. |
| <a id="br"></a>7 | `br` |  | V | Emits a newline into the text. |

## Behavior

- V: the word list is at 0x140671FD0 (8 string pointers, end bound qword_140672010), compared by exact string compare in order (0x1401E2415); the syntax is <name>, <name=value> or <name(...)>; a matched tag is cut out of the text; an unknown tag is copied through (the no-match path adds the tag length plus 2 before the append).

## Referenced by

- Observed behaviours: [EventAndTextTagStringsAreShared](../behaviors/EventAndTextTagStringsAreShared.md)

## Notes

Names are the game's own words. The same string literals are used by the text tag table, see EventAndTextTagStringsAreShared.

## Open questions

None recorded.
