# SceneScriptsNameStoryCharactersByCharacterByte

- **Kind:** observed behaviour
- **Scope:** engine (event unit references)
- **Area:** [Event system](../areas/event-system.md)
- **Affects:** [EventRef_ResolveSlot](../functions/EventRef_ResolveSlot.md), [Unit_FindByCharacter](../functions/Unit_FindByCharacter.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

An event instruction's unit reference is first looked up as an event unit number; when none matches and the reference is 1 to 73, 162 or 163, EventRef_ResolveSlot takes the unit whose character byte it is (Unit_FindByCharacter), so scene scripts can name a story character by its character byte.

## Behavior

- V: EventRef_ResolveSlot calls Unit_FindByCharacter(reference) when ScenePreview_FindEntry finds no unit of that event number and the reference is 162, 163 or 1 to 73; when the found unit's event number is 120 to 124, the reference becomes that number.
- I: a unit whose character byte is 0x80 or 0x81 can be named only by its event unit number, never by character.

## Open questions

? which stock scripts name units by character byte rather than by event number.
