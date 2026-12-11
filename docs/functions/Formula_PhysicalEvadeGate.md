# Formula_PhysicalEvadeGate

- **Address:** `0x140306C90`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `uint32_t Formula_PhysicalEvadeGate(void)`
- **Callers:** Formula_01_NormalAttack, Formula_102_WotLPhysical80MPDrain, Formula_104_WotLDistanceScaledPhysical, Formula_37_RendEquipment, Formula_38_StealEquipment, and 18 more
- **Callees:** Item_GetRecord, SceneVar_Read, Formula_LoadEvadeBytes, Formula_AdjustHitForTargetFlag, Formula_AdjustEvadeForTargetStatus, Formula_EvadeByAttackSide, and 1 more

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Second half of the physical attack setup: it applies the attacker's state modifiers after the hands are read and returns whether the action may continue.

## Behavior

- V: It calls Formula_LoadEvadeBytes first, so the hand values are always refreshed before the modifiers.
- V: Attacker +0x99 & 1 zeroes the dword at 0x1407B0781 (the four hand bytes).
- V: Attacker +0x62 & 0x30 halves the working byte at 0x1407B077F, and +0x63 & 0x10 zeroes the dword at 0x1407B0781.
- V: It calls Formula_AdjustHitForTargetFlag and Formula_AdjustEvadeForTargetStatus, then for weapon categories 11 and 12 reads scene variables 35 and 36 and scales the byte at 0x1407B077F by three quarters when variable 36 is 1.
- V: It returns true only when the byte it finally tests is zero.
- V: Twenty-three callers, nearly all physical formulas.
- V: this is the physical gate of the formula blocks (proposed name Formula_PhysGate): after the evade bytes are prepared it calls Formula_EvadeRoll and returns 1 when R+0 is 0 (the hit failed), else 0; 23 formula functions call it directly.
- V: for item category 11 or 12 (record +5 of the item word at g_FormulaBlock +0x0A) it scales the baseline byte by 3/4 when SceneVar 36 is 1 and by 3/4 again when SceneVar 35 is 3 or 4.
- V: each three-quarter step multiplies the byte by 3 with an address computation, then divides by 4 rounding toward zero (the sign-adjusted shift right by 2) and stores the byte back: the baseline b becomes floor(3b / 4), and with night and weather 3..4 together floor(3 floor(3b / 4) / 4). The steps are at 0x140306D12 (night) and 0x140306D39 (weather).
- V (seen live 2026-11-30, a night random battle, a category 11 bow at distance 3): the attack preview's hit percent changed when scene variable 36 or 35 was written between two previews, so the preview runs this gate too.
- V (2026-12-11): renamed from Formula_PhysicalEvadeGate. The unit read for evade is g_BattleActingUnit, the target (as in Formula_LoadEvadeBytes).
- V: order after Formula_LoadEvadeBytes: the caster's +0x99 bit 0x01 clears the four evade bytes; the caster's +0x62 & 0x30 halves the hit baseline; the caster's +0x63 bit 0x10 clears the four bytes; Formula_AdjustHitForTargetFlag; Formula_AdjustEvadeForTargetStatus; when the item record of the strike's weapon (g_FormulaBlock +0x0A) has category 11 or 12 (byte +5), scene variable 36 == 1 takes the baseline to 3/4 and scene variable 35 being 3 or 4 takes it to 3/4 again; then Formula_EvadeByAttackSide and Formula_EvadeRoll.
- I: since every modifier writes after the load, a change made to the evade bytes right after Formula_LoadEvadeBytes still passes through the caster's clears and the side rule.

## State touched

- Calls: [Item_GetRecord](Item_GetRecord.md), [SceneVar_Read](SceneVar_Read.md), [Formula_LoadEvadeBytes](Formula_LoadEvadeBytes.md), [Formula_AdjustHitForTargetFlag](Formula_AdjustHitForTargetFlag.md), [Formula_AdjustEvadeForTargetStatus](Formula_AdjustEvadeForTargetStatus.md), [Formula_EvadeByAttackSide](Formula_EvadeByAttackSide.md)

## Referenced by

- Called by: [Formula_02_WeaponCastsSpell](Formula_02_WeaponCastsSpell.md), [Formula_06_WeaponDrainHP](Formula_06_WeaponDrainHP.md), [Formula_101_Physical80HPDrain](Formula_101_Physical80HPDrain.md), [Formula_99_SpeedTimesWeaponPower](Formula_99_SpeedTimesWeaponPower.md)
- Observed behaviours: [ScenarioWeatherLevelAndNightFlag](../behaviors/ScenarioWeatherLevelAndNightFlag.md)

## Notes

V: the scene variables are read through sub_1402332D8, the same accessor the battle code uses elsewhere.

## Open questions

None recorded.
