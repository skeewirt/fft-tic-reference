# BattleTriggerConditionOpcodes

- **Kind:** registry
- **Area:** [Event system](../areas/event-system.md)
- **Resolved by:** [BattleEventCond_Eval](../functions/BattleEventCond_Eval.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The opcodes of the battle trigger-condition words (the EnhancedBattleEvent condition column), with the result of BattleEventCond_Eval and the number of argument words the builder writes after each. Opcodes not listed are always false.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="scenevarequals"></a>1 | `SceneVarEquals` |  | V | SceneVar_Read(a2) == a3; arguments: event_var, values[0] (when present). |
| <a id="unitpresent"></a>4 | `UnitPresent` |  | V | The unit named by a2 exists; argument: the CharaControlId byte. |
| <a id="unithpatleast"></a>5 | `UnitHpAtLeast` |  | V | HP >= a3; arguments: unit, values[0]. |
| <a id="unithpatmost"></a>6 | `UnitHpAtMost` |  | V | HP <= a3. |
| <a id="unithppercentatleast"></a>7 | `UnitHpPercentAtLeast` |  | V | 100 x HP / (max HP + 1) >= a3. |
| <a id="unithppercentatmost"></a>8 | `UnitHpPercentAtMost` |  | V | The same with <=. |
| <a id="actingunitis"></a>11 | `ActingUnitIs` |  | V | The acting unit is the one named by a2 (by event unit number, or by character number with event unit number 120..124). |
| <a id="sidecounttest"></a>22 | `SideCountTest` |  | V | Battle_CheckOutcome() == 0: the battle is won by the stock rule (no enemy left in the fight, or a key enemy down). The builder writes the opcode word only. |
| <a id="unitontile"></a>24 | `UnitOnTile` |  | V | The unit stands on tile (a3, a4) layer a5; arguments: unit, values[0..2] (exactly three). |
| <a id="startevent"></a>25 | `StartEvent` |  | V | Writes scene variable 39 = a2 and returns 2 (fired); argument: event_id. |
| <a id="starteventandflag"></a>28 | `StartEventAndFlag` |  | V | As 25, plus GlobalWork +108 = 1. |
| <a id="allothersingroupzero"></a>29 | `AllOthersInGroupZero` |  | V | False when a present unit with a non-zero event unit number other than a2 is not in status group 0. |
| <a id="showguide"></a>30 | `ShowGuide` |  | V | Guide_TryAutoShow(_, a2); returns 2; argument: guide. |
| <a id="situationflagset"></a>31 | `SituationFlagSet` |  | V | The situation flag byte a2 is set; argument: situation_flag. |
| <a id="situationflagclear"></a>32 | `SituationFlagClear` |  | V | The situation flag byte a2 is clear. |
| <a id="characteraliveorabsentsaved"></a>33 | `CharacterAliveOrAbsentSaved` |  | V | Unit_FindByCharacter(a2) >= 0 or == -4 (in the party's saved records). |
| <a id="characteronfield"></a>34 | `CharacterOnField` |  | V | Unit_FindByCharacter(a2) >= 0. |
| <a id="previewentryexists"></a>35 | `PreviewEntryExists` |  | V | A ScenePreview entry with key a2 exists with a slot below 21. |
| <a id="sceneobjectontile"></a>37 | `SceneObjectOnTile` |  | V | Any scene object whose preview unit has tile (a3, a4), layer a5 and byte +4 == a2. |
| <a id="nevertrue"></a>39 | `NeverTrue` |  | V | Evaluates false; the two stock rows carry arguments the builder never copies. |

## Behavior

- V: the argument count the scan steps by is tbl_EventTriggerCondArgc (0x140672140), one byte per opcode.
- V: opcodes 2, 3, 9, 10, 12..21, 23, 26, 27, 36 and 38 are false.

## Referenced by

- Observed behaviours: [EventConditionTablesAreByteCode](../behaviors/EventConditionTablesAreByteCode.md)

## Notes

The words are built by ScenarioSetup_ApplyRecord and scanned by SceneTransition_CheckTables.

## Open questions

? what unit byte +4 is (opcode 37).
