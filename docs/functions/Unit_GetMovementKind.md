# Unit_GetMovementKind

- **Address:** `0x140283AB8`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `char Unit_GetMovementKind(BYTE *unit)`
- **Callers:** Battle_MovePath_Write, Formula_KnockbackCalc, SceneUnit_StartKnockSlide, SceneUnit_FrameRecord, UnitSprite_DepthSort, sub_140262A9C, sub_140262B20, sub_1402696E8, sub_14027032C
- **Callees:** none

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Answers how a unit moves, as one byte of bits, for everything that draws it: the walk, a slide, its height in water.

## Behavior

- V: from the unit's ability bytes +0x9D and +0x9E: 0x20 Waterwalking, else 0x10 Swim; 0x02 the ability 508; 0x80 Fly, or else 0x08 Teleport or Master Teleportation; 0x40 with Levitate or the status Float, which also takes 0x30 out.
- V: a Toad or a Chicken (+0x63 & 6) does not fly here, but keeps 0x08: the test at 0x140283B37 reads +0x9D as it is.
- V: Lavawalking, Waterbreathing and Ignore Elevation are not in the answer.
- V: it decides nothing about tiles: which tiles a unit may cross and stop on is Battle_MoveRangeSetup's.
- V: Battle_MovePath_Write keeps the byte with the path, and the scene object holds it at +0x125 while the walk is played; sub_1401FE59C takes the flying program for 0x80, else the floating one for 0x40, else walks and leaps.
- V: Formula_KnockbackCalc reads only its sign (0x80): a unit that flies takes no fall damage.
- V: the three sprite functions test 0x60 (on the water's surface) and 0x10 (at swimming depth).

## Notes

Was sub_140283AB8.

## Open questions

? no reader of bit 0x02 was found.
