# BattleSceneWindowTemplatesLang0

- **Kind:** table
- **Area:** [UI framework](../areas/ui-framework.md)
- **Storage:** Executable
- **Address:** `0x140813340`
- **Rows:** 800 bytes of window records
- **Keyed by:** window slot
- **Row layout:** [SceneWindowTemplateRow](../structs/SceneWindowTemplateRow.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

Old window records (rectangles, flags, pointers) of the after-battle 'New Party Member' screen, text language 0. Verdict: designer-data.

## Behavior

- V: Battle_InitScene selects this block by the text language record (0 selects the lang0 block)
- V (seen live 2026-12-07): the screen is the after-battle 'New Party Member' screen (ffto_battle_join.uib); Battle_InitScene parks the block as g_BattleMenuBlock while the screen runs, and hardware watches on the pointer and on records of the block saw no access while it waited for Recruit / Refuse: the Enhanced screen does not use these records.

## Notes

Our names. Tags: V reader, I layout.

## Open questions

- ?: exact record size and field layout
