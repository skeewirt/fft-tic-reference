# MessageGroup_Clear

- **Address:** `0x1401DF028`
- **Area:** [Event system](../areas/event-system.md)
- **Prototype:** `void MessageGroup_Clear(void *manager)`
- **Callers:** EventScript_Run, sub_1402BB6B0
- **Callees:** not recorded

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Empties the groups of dialogue lines.

## Behavior

- V: frees every node of the list at +24 of the manager (152 bytes each) and sets the count at +32 to 0.

## Notes

Name is ours.

## Open questions

None recorded.
