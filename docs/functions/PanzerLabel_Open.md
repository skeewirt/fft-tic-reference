# PanzerLabel_Open

- **Address:** `0x1401EC278`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `void *PanzerLabel_Open(void *list, int label, int *lineOut)`
- **Callers:** UnitHelpMessage_PickLine, UnitMessage_Queue, BarProfitMessage_Queue, sub_140233588, sub_1402C72B8, sub_1402C6514
- **Callees:** ScionLabel_Resolve, PanzerText_Open, EventTask_WaitFrame, SceneTask_WaitFrame, Mem_Alloc, sub_14001A274, sub_140031D7C

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Opens the text file of a ScionLabels label and returns the line, waiting until the file is loaded.

## Behavior

- V: ScionLabel_Resolve turns the label into a file key and a line id; PanzerText_Open of the file key, waiting (EventTask / SceneTask WaitFrame) until it is loaded.
- V: finds the line whose id equals the label's line id in the file's line list, wraps the text in a BattlePanzerResource kept in the caller's list, writes the line id to *lineOut and returns the PanzerText.

## State touched

- Calls: [ScionLabel_Resolve](ScionLabel_Resolve.md), [PanzerText_Open](PanzerText_Open.md), [EventTask_WaitFrame](EventTask_WaitFrame.md), [SceneTask_WaitFrame](SceneTask_WaitFrame.md), [Mem_Alloc](Mem_Alloc.md)

## Referenced by

- Appears in flows: [SpokenAbilityLine](../flows/SpokenAbilityLine.md)
- Called by: [BarProfitMessage_Queue](BarProfitMessage_Queue.md), [UnitHelpMessage_PickLine](UnitHelpMessage_PickLine.md), [UnitMessage_Queue](UnitMessage_Queue.md)
- Observed behaviours: [VoiceBankIndex](../behaviors/VoiceBankIndex.md)
- Reads file formats: [PanzerTextFile](../formats/PanzerTextFile.md)

## Open questions

None recorded.
