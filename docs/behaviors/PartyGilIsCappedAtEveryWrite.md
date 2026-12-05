# PartyGilIsCappedAtEveryWrite

- **Kind:** observed behaviour
- **Scope:** engine (party gil, event variable 44)
- **Area:** [Items and shops](../areas/items.md)
- **Affects:** [EventVar_Write](../functions/EventVar_Write.md), [SceneVar_Write](../functions/SceneVar_Write.md), [Party_AddGil](../functions/Party_AddGil.md), [Party_GainGil](../functions/Party_GainGil.md), [Errand_ApplyResult](../functions/Errand_ApplyResult.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The party's gil is held at most at 99,999,999. The cap is not one check: each routine that writes the gil clamps the new value itself with its own copy of the constant.

## Behavior

- V: five instructions load 99,999,999 (mov r32, 5F5E0FFh) as the cap of a gil write: SceneVar_Write 0x140233397 and EventVar_Write 0x1402E993F (variable 44 is the gil), Party_AddGil 0x1402846A2, Party_GainGil 0x14030CF8A, Errand_ApplyResult 0x1403700D4. No other instruction of the code loads that value except Battle_Init (below).
- V (live 2026-12-04, cap changed to 12,345 at all five in memory): EventVar_Write(44, 50,000) stored 12,345; with 1,000 gil, Party_AddGil(20,000) stored 12,345 and returned it.
- V: Battle_Init (sub_1401E9B1C 0x1401E9BC8) also stores 99,999,999, into the qword at battle control +0xA83D0; that dword is a frame counter, not gil: BattleControl_FrameUpdate adds to it each frame and, when it reaches the limit at +0xA83CC (non-zero), clears the limit and byte_142FCF84A; the objective camera tour (sub_1401EA2F0) resets it. Starting it at 99,999,999 makes a fresh battle's counter read as already run out.

## Open questions

? what byte_142FCF84A gates (also read by sub_140213F14).
