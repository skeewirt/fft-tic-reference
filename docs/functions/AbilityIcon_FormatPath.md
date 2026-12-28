# AbilityIcon_FormatPath

- **Address:** `0x1400FBFF8`
- **Area:** [UI framework](../areas/ui-framework.md)
- **Prototype:** `int AbilityIcon_FormatPath(char *out, unsigned int number, int64_t size)`
- **Callers:** JobCommand_FormatIconPath, sub_140109134, sub_1401113B8, sub_140153CA0, UICell_SetAbilityIcon
- **Callees:** Icon_FormatPath, Str_Format

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Writes the path of ability icon `number`: the Icon row 11 template (ability/textureparts/a_%03d_uitx) formatted with the number.

## Behavior

- V: Icon_FormatPath(11, template) then Str_Format(out, size, template, number); no range test: any number names a_<number>_uitx (three digits at least).
- V: the number is an ability row's icon field (Ability-en IconId, row +4) at sub_140109134, sub_1401113B8 (the ability detail: its Icon_category part comes from the ability's kind, Ability_GetAuxRecord 6 / 7 / 8, not from this number) and sub_140153CA0 (the battle command list); UICell_SetAbilityIcon (job screen and Job Tree ability cells) draws number 51 when its last argument is set and nothing for a number of 0 or less.
- V: JobCommand_FormatIconPath calls it with 34 for command icon numbers 25 and 26.
- V (data): the game ships a_000..a_054 (96 x 96); the UIAbilityIcon table (55 rows) is read by no code.
- V (seen live 2026-12-09): an ability row whose icon field was 513 drew a_513_uitx in the Learn Abilities list and its detail panel.

## State touched

- Calls: [Icon_FormatPath](Icon_FormatPath.md), [Str_Format](Str_Format.md)

## Referenced by

- Called by: [JobCommand_FormatIconPath](JobCommand_FormatIconPath.md), [UICell_SetAbilityIcon](UICell_SetAbilityIcon.md)

## Open questions

None recorded.
