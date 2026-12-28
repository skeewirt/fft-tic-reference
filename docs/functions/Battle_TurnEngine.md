# Battle_TurnEngine

- **Address:** `0x14030F030`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int __fastcall Battle_TurnEngine(int reset)`
- **Callers:** `Battle_TurnStep` (`0x1402029DC`, call at `0x1402029E8`), `BattleLoad_StepFresh` (`0x140304712`), `sub_14030476C` (`0x140304997`), `Battle_AITurnRun` (`0x14038A468`)
- **Callees:** `sub_14002630C`, `sub_14030A410`, `Status_FilterPendingSets`, `BTurn_StatusFlags`, `BTurn_OnTurnStartStatus`, `sub_14030C240`, `sub_14030C2C0`, `sub_14030D1CC`, `BTurn_IsUnitDone`, `BTurn_FinishUnit`, `AbilityAction_GetRecord`, `SceneVar_Read`, `SceneVar_Write`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The battle turn state machine: ticks CT, picks the next unit, starts and finishes turns, and resolves charged actions.
It returns an action code `slot | 0x100/0x200/0x300/0x500` (or `0xFF00` on the loop guard) that the caller interprets.

## Behavior

- V: `reset != 0` (the argument 1) clears `dword_14186B044` (phase), sets `dword_1407B0708 = -1`, clears the four
  words at `0x14186B020`; in all 21 records it clears `+0x41` (CT), `+0x1B8` and `+0x1BB` and sets `+0x18D = 0xFF`;
  it zeroes the 32 bytes at `0x14186B000` and copies them over `0x14186AFA0` (the stored action a mimic copies, not
  per-team arrays), clears `g_BattleSimulating`, then returns `0xE000` (`0x14030F0A6`-`0x14030F103`).
- V: 21 bytes at `0x1437A5BE0`, one per slot, hold in phases 5 and 6 the unit's countdown result waiting to be
  applied and in phases 13 and 14 the mimics that still have to copy the stored action.
- V: phase 14 returns `slot | 0x500` for a mimic whose copy failed; no path returns `0x400`.
- V: phases are dispatched from `dword_14186B044` at `0x14030F126`: 0 tick, 1 select, 2 pending-action countdown,
  3 pending-action ready, 4 status counters, 5 build finished table, 6 pop finished unit, 9 battle start,
  10 active-unit wait, 13/14/15/17/19 clean-up.
- V: phase 0 (`0x14030F46C`): for every unit with `BTurn_StatusFlags & 1 == 0`,
  `CT = min(CT + speed, 0xFE)` with speed `+0x40`, halved on Slow (`flags & 0x20`) and x1.5 on Haste (`flags & 0x10`).
- V: phase 1 (`0x14030F349`): picks the highest CT `> 99` (ties to the lowest slot), or the unit with dword
  `+0x1F8 & 0x400` (bit 10 of the unit flag word, the OverrideEntryData acts_first column; V: it is only considered once some unit has CT above 99, the unit with the bit then acts first whatever its CT, its CT is first set to the highest CT found and the bit cleared); sets the winner's CT to `CT % 100` (255 -> 0), clears the extra-turn bit, sets `+0x1B8 = 1`,
  `+0x2E = 1`, `+0x1BA = 0`, sets phase 10 and `dword_1407B0708 = slot`, returns `slot | 0x100`.
  V (live 2026-11-29): a CT of 142 became 42 at the pick (the write at `0x14030F40E`).
  A unit with `+0x61 & 4` is skipped with CT forced to 99.
- V: phase 9 (`0x14030F4C8`): highest CT above the bound in ebx (254, see below; an earlier reading said 'without the 100 threshold') (every unit starts a battle at CT 0: the start, argument 1, clears +0x41 of all 21 records at `0x14030F0C0` before deployment, and the party units placed
  at deployment are built with CT 0 by UnitWork_BuildFromSave; an earlier '1..99 from `Unit_ApplySpawnRecord`' was the level byte at work +41 decimal), then the same turn-start writes and `slot | 0x100`.
- V: phase 2 (`0x14030F302`-`0x14030F344`): for every unit with `BTurn_StatusFlags & 0xF == 0` it lowers the pending-action
  timer `+0x18D` by one only when `timer - 1` is at most `0xFD` (an unsigned compare at `0x14030F321`), so a timer of 0 or
  `0xFF` is never changed: `0xFF` (no action pending) is held for good, then phase 3. A unit with the Readying bit set and
  the timer at `0xFF` is never released (seen live 2026-12-21: such a unit kept its Readying pose and its turns came as usual).
- V: phase 3 returns `slot | 0x200` when a unit's `+0x18D` pending-action timer is 0; phase 6 returns `slot | 0x300`
  for units in the finished table; phase 10 returns `slot | 0x100` while the active unit is not done and finishes it
  when `BTurn_IsUnitDone` is true (`0x14030F776`-`0x14030F7A9`).
- V: the internal loop guard returns `0xFF00` after 1200 steps (compare at `0x14030F7D0`, limit 0x4B0).
- V (2026-12-26): the answer is one dword: the unit's slot in the low byte, the code above it. `Battle_TurnStep` (`0x1402029F2`) and
  `Battle_AITurnRun` (`0x14038A644`) take the two apart with the masks `0xFF` and `0xFF00`.
- V (2026-12-26): the two searches for the next unit, phases 1 and 9, start with `0xFF` as the unit found (`0x14030F356`, `0x14030F4F6`)
  and take it for 'nobody' at the end (`0x14030F397`, `0x14030F53D`).
- V: the threshold 99 is an instruction operand loaded three times (r8d = 63h at 0x14030F120 and at the loop re-entry 0x14030F7D9, which phase 1 copies into bp, and at 0x14030F3D8 for the CT a unit with +0x61 & 4 is parked at); the CT the chosen unit keeps is computed at 0x14030F3F6..0x14030F406 (bp x 51EB851Fh, high half >> 5, x 100, subtracted: bp % 100).
- V: phase 9's pick starts from si = bx, and ebx = 0FEh (the tick cap, set at 0x14030F136) on every pass, so that pick takes only a unit whose CT is above 254.
- V (seen live 2026-11-30, a random battle with the three 63h operands and the % 100 changed to a threshold of 50): enemies resumed at CT 85 took turns at once and kept 35; a unit that waited (CT 2 + 40) was picked again two ticks later at 54 and kept 4.
- I: phases 13-19 are the clean-up of the action (status application, removal, charge resolution); see C4.
- V: phase 4 (the countdown loop with the tests at 0x14030F273 / 0x14030F27D): for every unit present and not Jumping it decrements the countdown bytes +0x66.. of the statuses 24..38 whose bit is in the applied set and not in innate a (tests at 0x14030F273 / 0x14030F27D on their byte 3, +0x1F2 and +0x5A), queues the removal at 0, and runs Status_FilterPendingSets(0).
- V: phase 19 (0x14030F595): the unit whose turn ended (g_BattleActiveUnit), unless absent, Crystal, KO, Jumping (+0x61 & 0x64), Stone or Chest (+0x62 & 0x81): Battle_ResultReset, then Poison (+0x64 bit 0x80) writes HP damage = max HP >> 3 at block +6 and 0x80 at block +39, else Regen (bit 0x40) writes the heal max HP >> 3 at +8 and 0x40 (the two shifts at `0x14030F60E` / `0x14030F624`, the only max HP >> 3 in the code); a non-zero +39 returns `slot | 0x300` (the result is applied), else on to the next phase. Phase 19 sets g_BattleTurnPhase to 15 first; phases 15 (BTurn_QueueTerrainPoison) and 17 (BTurn_QueueInvisibilityEnd) jump to the same `jz` with their own result.
- V (2026-12-27): phase 3 takes a unit with BTurn_StatusFlags & 0xF = 0 and counter +0x18D = 0, sets phase 9 and dword_1407AE2C8 to its slot and returns 0x200 | slot. The counter is set to 0xFF, except for a performing unit (+0x61 & 0x01), whose charge time is loaded again (also written to +0x1BD).

## State touched

- Calls: [Status_FilterPendingSets](Status_FilterPendingSets.md), [BTurn_StatusFlags](BTurn_StatusFlags.md), [BTurn_OnTurnStartStatus](BTurn_OnTurnStartStatus.md), [sub_14030D1CC](sub_14030D1CC.md), [BTurn_IsUnitDone](BTurn_IsUnitDone.md), [BTurn_FinishUnit](BTurn_FinishUnit.md), [AbilityAction_GetRecord](AbilityAction_GetRecord.md), [SceneVar_Read](SceneVar_Read.md), [SceneVar_Write](SceneVar_Write.md)

## Referenced by

- Called by: [BattleLoad_StepFresh](BattleLoad_StepFresh.md), [Battle_AITurnRun](Battle_AITurnRun.md), [Battle_TurnStep](Battle_TurnStep.md), [sub_14030476C](sub_14030476C.md)
- Observed behaviours: [AKnockedOutUnitBecomesACrystalAChestOrGetsUp](../behaviors/AKnockedOutUnitBecomesACrystalAChestOrGetsUp.md), [BattleForkDeterminism](../behaviors/BattleForkDeterminism.md), [BattleStatChangeAndCtGainSteps](../behaviors/BattleStatChangeAndCtGainSteps.md), [EveryUnitStartsABattleAtCtZero](../behaviors/EveryUnitStartsABattleAtCtZero.md), [JobNinetyThreeIsTestedAcrossTheBattleCode](../behaviors/JobNinetyThreeIsTestedAcrossTheBattleCode.md), [PerUnitArraysInGlobalMemoryAreTwentyOneWide](../behaviors/PerUnitArraysInGlobalMemoryAreTwentyOneWide.md), [PoisonAndRegenActAtTheEndOfTheUnitsTurn](../behaviors/PoisonAndRegenActAtTheEndOfTheUnitsTurn.md), [PoisonAndRegenTakeAnEighth](../behaviors/PoisonAndRegenTakeAnEighth.md), [SlotIndexCarriersAreBytesAndFiveBits](../behaviors/SlotIndexCarriersAreBytesAndFiveBits.md), [TheByteFFhStandsForNoUnit](../behaviors/TheByteFFhStandsForNoUnit.md), [UnitEventFlagWord](../behaviors/UnitEventFlagWord.md), [WalksOverTheUnitTableEndAtAFieldOffset](../behaviors/WalksOverTheUnitTableEndAtAFieldOffset.md)

## Notes

Called once per frame by the player command path and in a loop by the AI path. It is the only writer of
`dword_14186B044` and `dword_1407B0708`.
Addresses: the conditional jump at 0x14030F634 (phase 15, the Poison / Regen result), the CT byte load at 0x14030F49C (phase 0, the CT gain) and phase 4's filter call (0x14030F29B).

## Open questions

The exact per-unit work of phases 13/14/15/17 (it overlaps the action resolution documented by C4); phase 19 is read (Poison / Regen).

V (seen live 2026-11-30, a write watch on battle unit 0's CT at a random battle's load): the CT written by Unit_BuildFromRecord was cleared at `0x14030F0C7` (the store at `0x14030F0C0`) while the deployment screen loaded; a placed party unit's CT was written at `0x140275BFC` (UnitWork_BuildFromSave). With both stores raised for a test every unit read CT 50 at deployment and the first turns came 9 ticks in.
