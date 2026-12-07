# GenericSheetsHaveFewUnusedPoses

- **Kind:** observed behaviour
- **Scope:** engine (battle unit sprites, game data)
- **Area:** [Graphics](../areas/graphics.md)
- **Affects:** [EvtchrBlock](../formats/EvtchrBlock.md), [SceneUnit_StepSequence](../functions/SceneUnit_StepSequence.md), [SceneUnit_RequestMotion](../functions/SceneUnit_RequestMotion.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Which poses of the generic jobs' sheets no animation of the game shows: a handful on the standard human layout, 19 on the robed layout. One event character block, 79, is drawn on the generic male Knight body.

## Behavior

- V (game data, 2026-12-06): of the frames the type-1 frame file defines, 32, 34, 59, 60 and 61 appear in none of the 252 sequences of battle_type1_seq.bin; the generic sheets have art there (arms up from two other angles, hands at the chest, one hand raised with the other at the chest).
- V (game data): of the type-2 (robed) frames, 59, 61 and 182..198 appear in none of the 252 sequences of battle_type2_seq.bin; the robed generic sheets have art there (casting and arm poses seen from behind, and one falling pose at 198).
- V (game data): type-1 frames 72 and 73 (a low crouch) appear only in sequences 72, 73 and 104..109; frames 74..83 appear only in sequences 100 and 101 and are blank on the generic sheets.
- V (game data, 560 enhanced scripts): opcode 0x11 (SceneUnit_ApplyModeAndAction) asks for 109 distinct action codes, 25 of them below 500 (1, 2, 3, 4, 5, 12, 13, 22, 23, 25, 26, 27, 32..36, 43, 44, 48, 49, 53, 62, 66, 85; code 2 is 1,047 of the 6,702 uses); code c becomes request c + 1 (SceneUnit_RequestMotion), so sequences 2 (c + 1) and 2 (c + 1) + 1.
- V (game data): block 79's palette 0 is identical to palette 0 of the generic male Knight sheet (battle_knight_m_spr.bin, colours 1..15), and its frames show the Knight's body (white cape with the blue mark, green tunic) staggering, thrown, falling and lying on its back.
- I: block 79 drawn on a male Knight unit would show in that unit's colours (event sprite frames take the unit's palette word: EventSpritesDrawOnAnyUnit); not yet seen live on a Knight.
- V (game data, palettes of all 143 blocks compared): 13 blocks share at least one palette with a generic sheet.
- I (compared by eye with the generic sheets): of those, only 79 (Knight) and 71 (Squire, turning in place) are generic bodies; the others are story characters that reuse a generic palette.

## Notes

Battle motions read from the ability table (0x140672DA0) and the weapon table (0x140673890) for the comparison; the generic battle states (walking, hits, KO) come from other code and were not separated.

## Open questions

? whether any code draws the unused frames outside the classic sequences.
