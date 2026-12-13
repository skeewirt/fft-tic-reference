# BattleMsg_AnnounceAction

- **Address:** `0x140238444`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int64_t BattleMsg_AnnounceAction(uint8_t *action, int slot, int arg)`
- **Callers:** sub_140206344
- **Callees:** Ability_GetAuxRecord, SceneObject_FindByUnitIndex, SceneVar_Read, VoicePattern_HasSpellMessage, BattleMsg_Dispatch

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

When a unit starts an action: the caster's chant (battle message kind 5, a spell quote and its voice line) or the plain message of kind 7.

## Behavior

- V: `action` is the battle action block (+1 the command byte, +2 the ability word); the unit's fields come from its battle record (slot 0..20), else fixed stand-ins. Clears bit 0 of the caster's scene object flag byte first.
- V: the chant is taken only when all hold: the command byte is not in the list at 0x140672168 (ended by 0xFF); the job (+0x03) is not 90 or 93; the ability word, read as a signed 16-bit value, is below 368; the ability's aux record (Ability_GetAuxRecord) has bit 0x02 at +5; the unit has neither Invisibility nor Toad (+0x63 & 0x12).
- V: and further: dword_140782A24 has no 0x60000 bits; the chant setting holds (dword_142E7FB6C, or when it is -1: g_ConfigData +61, else scene variable 33's low nibble at most 3); the unit has none of Undead (+0x61 0x10), Chicken (+0x63 0x04), Confusion, Silence, Vampire (+0x62 0x1C), Charmed, Sleep (+0x65 0x30); and VoicePattern_HasSpellMessage(unit +0x1FC, job, +0x02 != 0xFF).
- V: then it sets the scene object flag, g_BattleLineAbility = ability word & 0x1FF, and calls BattleMsg_Dispatch(5, 0, slot, 0, arg, action): BattleMsg_Dispatch keeps the ability (& 0x1FF again) and starts the scene task sub_140233588, which shows the chant text of the ability (its text key is built from the ability id there) with the voice line SpellMessage_Find(voice pattern, ability).
- V (seen live 2026-12-09, casts of Moogle): a generic unit (a Squire) never reached the chant branch, also with dword_142E7FB6C set to 1; with name id 1 written into its +0x1FC the same cast took it (ability 60 at the g_BattleLineAbility store) and Moogle's chant balloon showed before the summon. Under fast-forward the balloon passed without being seen.
- V: otherwise BattleMsg_Dispatch(7, 0, slot, 0, ...), its fifth argument `arg` when aux +3 bit 0x40 is set (and dword_140782A24 has no 0x60000 bits), else 0, except that abilities 436, 442, 355 and 356 send nothing on the path for commands outside the list and abilities without aux +3 bit 0x40; ability 439 also sets a flag on the unit's scene object.

## State touched

- Calls: [Ability_GetAuxRecord](Ability_GetAuxRecord.md), [SceneObject_FindByUnitIndex](SceneObject_FindByUnitIndex.md), [SceneVar_Read](SceneVar_Read.md), [VoicePattern_HasSpellMessage](VoicePattern_HasSpellMessage.md), [BattleMsg_Dispatch](BattleMsg_Dispatch.md)
- Reads: [g_BattleUnitTable](../globals/g_BattleUnitTable.md)

## Referenced by

- Appears in flows: [SpokenAbilityLine](../flows/SpokenAbilityLine.md)
- Observed behaviours: [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md), [NameNumberReaders](../behaviors/NameNumberReaders.md)

## Notes

Was sub_140238444 (its hand-written sheet merged here: the job gate, the kind-7 path and aux +3 bit 0x40 choosing the fifth argument). The chant text and voice are keyed by the ability id alone: an id above 511 cannot name one (the & 0x1FF; the aux record is read with the id & 0x1FF at 0x14023846C).

## Open questions

? the command list at 0x140672168 and the two command compares before it (registers the decompiler loses); ? what kind 7 shows.
