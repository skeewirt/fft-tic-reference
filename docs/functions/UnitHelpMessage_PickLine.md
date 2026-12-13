# UnitHelpMessage_PickLine

- **Address:** `0x1400F8D6C`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int UnitHelpMessage_PickLine(int job, int nameKey)`
- **Callers:** UnitMessage_Queue
- **Callees:** Unit_GetVoicePatternId, UnitHelpMessage_Find, sub_1401E8AF4, PanzerLabel_Open

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Picks, at random, one help line of the unit's voice pattern and opens it as a Panzer label.

## Behavior

- V: pattern = Unit_GetVoicePatternId(job, nameKey, 1); row = UnitHelpMessage_Find.
- V: copies the eight label dwords +0xC..+0x28 of the row, keeps the positive ones and picks one at random (xorshift); returns PanzerLabel_Open of it.

## State touched

- Calls: [Unit_GetVoicePatternId](Unit_GetVoicePatternId.md), [UnitHelpMessage_Find](UnitHelpMessage_Find.md), [PanzerLabel_Open](PanzerLabel_Open.md)

## Referenced by

- Called by: [UnitMessage_Queue](UnitMessage_Queue.md)
- Observed behaviours: [NameNumberReaders](../behaviors/NameNumberReaders.md)

## Open questions

None recorded.
