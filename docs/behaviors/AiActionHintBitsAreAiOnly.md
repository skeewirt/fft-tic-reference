# AiActionHintBitsAreAiOnly

- **Kind:** observed behaviour
- **Scope:** engine (ability aux flags4)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [Action_BuildCurrentAction](../functions/Action_BuildCurrentAction.md), [Battle_ResolveAction](../functions/Battle_ResolveAction.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Bytes 0..2 of an ability's flags4 are hints for the enemy AI: they change what the AI tries and how it scores it, not what the action does. Only bits 0..1 and bit 24 reach the battle itself.

## Behavior

- V: the only reader outside the AI is Battle_ResolveAction: bits 0..1 to result byte +0x1A (the no-effect label) and bit 24 (+0x80: an unaffected target turns toward the attacker).
- I: so these bits change how AI-driven units (enemies, guests, units on Auto-battle) choose and aim an ability (whom it targets, whether line or arc paths are checked, whether Silence or Atheist stop it for the AI), not what the ability does when used.
- V: stock rows set bits 29 (42 rows) and 30 (19 rows), which no code reads.

## Open questions

None recorded.
