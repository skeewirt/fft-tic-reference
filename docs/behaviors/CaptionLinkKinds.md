# CaptionLinkKinds

- **Kind:** observed behaviour
- **Scope:** engine (event captions)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventUnitObject_ApplyId](../functions/EventUnitObject_ApplyId.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A Caption row's link word decides what kind of caption an event shows.

## Behavior

- V: link low word 115: the dword at +0xC is a CaptionFreeWord key and the free word text is shown.
- V: link low word 113: the dword at +0xC is a PlaceName key and the caption is a two-line place caption built from two PlaceName rows.
- V: other values do nothing.

## Open questions

None recorded.
