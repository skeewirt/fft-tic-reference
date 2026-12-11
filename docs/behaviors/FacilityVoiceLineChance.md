# FacilityVoiceLineChance

- **Kind:** observed behaviour
- **Scope:** engine (facility voice lines)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [FacilityVoice_PickLine](../functions/FacilityVoice_PickLine.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A FacilityVoicePattern row lists lines with a percent chance each; a roll decides whether the line is played.

## Behavior

- V: the list entries are 16 bytes; the weight at +8 is clamped to 100 and compared with a 0..99 roll of the global xorshift; the line value at +4 is passed on when the roll is below the weight.
- I: +8 is a percent chance and +4 a voice or line id; the two strings of each entry are never read.

## Open questions

? what the receiving routine does with the line value.
