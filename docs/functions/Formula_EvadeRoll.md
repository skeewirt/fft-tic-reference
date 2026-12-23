# Formula_EvadeRoll

- **Address:** `0x14030588C`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_EvadeRoll(void)`
- **Callers:** Formula_PhysicalEvadeGate, Formula_MagicEvadeGate, sub_1403072F8
- **Callees:** Formula_EvadeByteRoll

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The shared evade step of the physical and magic gates: scales the shown hit percent by the four evade bytes and rolls each of them.

## Behavior

- V: runs only when the ability word (g_FormulaBlock +8) is 0 or bit 0x02 of the ability record copy's flag byte (0x1407B079A, record +6) is set; otherwise it returns at once.
- V: the baseline is the byte at g_FormulaBlock +0x0F (0x1407B077F, the last byte of the 16-byte block) and the four evade bytes sit at 0x1407B0781..0x1407B0784 (block +0x11..+0x14), set by the gate that called. When any evade byte is >= the baseline it stores R+0 = 0 and R+44 = 0 (a sure evade, nothing rolled by chance).
- V: otherwise R+44 = R+44 * (the product of the four percentages 100 * (baseline - evade) / baseline, divided by 10^6) / 100, so the preview percent falls by each evade.
- V: then it calls Formula_EvadeByteRoll for the four bytes in order with reasons 1, 2, 3, 4 and stops at the first roll that fails the hit (the helper stores R+0 = 0 and R+2 = reason).
- V: each call also passes an item word of the target (g_BattleActingUnit), which the helper stores in R+4: for byte 0 the word +0x1E; for byte 1 the word +0x20, or the word +0x22 when +0x20 is 0xFF or 0x105 and above; for byte 2 the word +0x24, or +0x26 by the same test; for byte 3 the constant 0xFF.
- V (Formula_LoadEvadeBytes, the physical gate): byte 0 is the accessory's evade, bytes 1 and 2 the two hands' (a shield's, or a weapon's with the parry bit), byte 3 the job's. So a miss carries its reason 1..4 in R+2 and the item that made it in R+4.
- V (seen live 2026-12-22): a miss with reason 1 (the accessory's byte at 100) shows the label 'Cloak evasion!' over the target, also with the word +0x1E empty (255): R+2 = 1 and R+4 = 0xFF in the target's result, no damage.
- V (tested 2026-12-02): a hit missed by a target whose job evade byte was set to 95 (its other evade bytes 5 or less) had its block given R+2 = 2 and R+4 = the sword in the target's first hand before the result was applied: the target played its weapon guard, as for a parry (I: the roll's own reason was 4).
- V (seen live 2026-12-04, the routine called with a hit baseline of 100 and a shown hit of 100 while g_BattleSimulating was set): evade bytes 10 / 22 / 43 / 0 left the shown hit at 40, and 0 / 30 / 0 / 0 at 70 (the product of the four percentages, each rounded down); no roll changed the result block while the simulation flag was set.

## State touched

- Calls: [Formula_EvadeByteRoll](Formula_EvadeByteRoll.md)
- Writes: [ActionResult.hit_percent](../structs/ActionResult.md#hit_percent)

## Referenced by

- Called by: [Formula_05_WeaponAttackNoElement](Formula_05_WeaponAttackNoElement.md), [Formula_MagicEvadeGate](Formula_MagicEvadeGate.md)
- Observed behaviours: [EvadeCountsByAttackSide](../behaviors/EvadeCountsByAttackSide.md)

## Notes

Source: block B03. 441 bytes, read whole. Contract for a data formula: needs the baseline byte, the four evade bytes and R+44; writes R+0, R+2 and R+44. Crosscheck: the evade bytes 0x1407B0781..0x1407B0784 (block +0x11..+0x14) are read as the dword at 0x1407B0781 and its byte parts, RIP-relative operands. The bound 0x105 of the item test is built as 0xFF + 6 (mov edi, 0FFh; lea esi, [rdi+6]), so no 0x105 immediate appears.

## Open questions

? what the magic gate puts in the four bytes.
