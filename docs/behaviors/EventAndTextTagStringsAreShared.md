# EventAndTextTagStringsAreShared

- **Kind:** observed behaviour
- **Scope:** engine (event window words and text tags)
- **Area:** [UI framework](../areas/ui-framework.md)
- **Affects:** [EventText_ParseCommands](../functions/EventText_ParseCommands.md), [TextManager_Construct](../functions/TextManager_Construct.md), [EventWindowCommandWords](../registries/EventWindowCommandWords.md), [TextTagEntry](../structs/TextTagEntry.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The event window command words and the text manager's tag names point at the same merged string literals, so a word and a tag with one spelling are one string in the executable.

## Behavior

- V: forced = text tag 44, cursor = 42, cursorend = 43, noset = 45, valset = 46, time = 35, br = 1; crwait (0x140713908) is used only by the event word list.
- V: the string time is also addressed by SaveInfo_Serialize (0x1400B84B1) and sub_1404C7060 (0x1404C7250), so it is the save info key as well.
- I: a change to one of these strings therefore changes the others that share it (rests on the shared literal addresses).

## Open questions

None recorded.
