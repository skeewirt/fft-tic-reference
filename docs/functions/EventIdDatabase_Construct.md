# EventIdDatabase_Construct

- **Address:** `0x1401DBFF8`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void EventIdDatabase_Construct(EventIdDatabase *obj)`
- **Callers:** sub_1400B2738
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Constructor of the EventIdDatabase object kept in qword_143CD9DF0 (created in sub_1400B2738).

## Behavior

- V: vtables 0x140713648 and 0x140713608 (the second at object +8; its slot 2 is the thunk sub_1401DC218, which jumps to EventIdDatabase_Build).

## Open questions

None recorded.
