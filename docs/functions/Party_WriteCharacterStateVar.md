# Party_WriteCharacterStateVar

- **Address:** `0x1402C50E4`
- **Area:** [Unit data](../areas/unit-data.md)
- **Prototype:** `void Party_WriteCharacterStateVar(int character, int value)`
- **Callers:** Party_MarkCharacterGone
- **Callees:** SceneVar_Write

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes a story character's state variable: the scene variable the game keeps for that character, found from its character byte.

## Behavior

- V: character 162 writes scene variable 1013 and character 163 variable 1012, with the value given (SceneVar_Write).
- V: any other character walks tbl_CharacterStateVars (rows of eight bytes: three character numbers and the variable number, each a 16-bit word) and writes the variable of every row that holds the character in one of its three bytes; a character in no row writes nothing.
- I: the stock rows name eleven characters, one byte each, except one row that lists 15 in all three places and another that lists 72 with the same variable (two bytes of one character).

## State touched

- Calls: [SceneVar_Write](SceneVar_Write.md)
- Reads: [tbl_CharacterStateVars](../globals/tbl_CharacterStateVars.md)

## Referenced by

- Called by: [Party_MarkCharacterGone](Party_MarkCharacterGone.md)
- Observed behaviours: [SpecificCharacterBytesTestedInCode](../behaviors/SpecificCharacterBytesTestedInCode.md), [StoryCharactersHaveStateVariables](../behaviors/StoryCharactersHaveStateVariables.md)

## Notes

The name is ours (the database label was sub_1402C50E4). The values written are listed in the behaviour StoryCharactersHaveStateVariables.

## Open questions

None recorded.
