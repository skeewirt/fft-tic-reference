# LegacyMenuRowIcons

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x140692F20`
- **Rows:** 16 rows of 1 bytes
- **Keyed by:** wonder 0..15
- **Row layout:** [LegacyMenuRowIconsRow](../structs/LegacyMenuRowIconsRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The record block of each of the 16 wonders of the errands: the last 16 bytes of the list of errand finds at 0x140692EC0; a table of 88 u16 cell ids of the opening follows. Verdict: designer-data.

## Behavior

- V: bytes 96 to 111 of the list at 0x140692EC0, 0x11 to 0x20; the first 48 bytes are the blocks of the treasures (0x21..0x4D), the 48 between them say which treasure is a book (LegacyListRowSlot).
- V: Errand_ReportDialogueStep: when the errand found a treasure (grade word 1) it loads block list[find], for a wonder (2) block list[96 + find] with PackedBlock766_Load; sub_140374484 (the old list of wonders) loads the same.
- V: the u16 cell ids start at 0x140692F30; sub_14037C2EC reads them through sub_14031EB60.
- V (code 2026-12-31, all nine references of the buffer at 0x140D6D8B0 that PackedBlock766_Load fills): its picture is taken up only by world events (EventCmd_SetRecordOffset), Tavern_HasNewEntries and the steps of the old find lists (MenuCtl_Entry25, MenuCtl_Entry27, sub_14037270C, BookProgress_ResetConfirmInput), each through TimImage_Parse into the original picture memory, from which the Enhanced screens draw nothing. After an errand report nothing reads the block: the report names the find with Tavern_Say (sub_14036FED4).

## Notes

Our names, given before the use was known (it holds no icons). Tags: V.

## Open questions

- ?: what the 88 cell ids draw
