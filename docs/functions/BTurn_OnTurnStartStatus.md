# BTurn_OnTurnStartStatus

- **Address:** `0x14030F9A0`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int __fastcall BTurn_OnTurnStartStatus(int ct, uint8_t *unit)`
- **Callers:** `Battle_TurnEngine` (`0x14030F40E`)
- **Callees:** `Battle_ResultReset`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Runs the statuses that act when a unit's turn starts: Reraise, the Doom countdown, the end of Evading, low Brave, and for
a KO'd unit its countdown and what it turns into (a Crystal, a Chest, or an Undead unit getting up). The result goes to
the unit's result block at `unit + 0x1BE`.

## Behavior

- V: resets the result block (`Battle_ResultReset(unit + 0x1BE)`) and draws one random dword from the global xorshift
  state (`xmmword_1408E5FC8`); the KO branch reads its bits.
- V: KO (`+0x61` bit 0x20) without Undead (bit 0x10) and with Reraise (`+0x63` bit 0x20): HP heal = max HP / 10 (at
  least 1), KO and Reraise into the pending remove (`+0x1BE+34`, `+36` = 0x20), returns 2.
- V: a unit that is not KO (or any unit while `g_BattleSimulating` is set): Doom (`+0x65` bit 0x01) counts its counter
  `+0x75` down, and at 1 queues KO (`+0x1BE+29` = 0x20) unless the unit is Undead, returning 3; Evading (`+0x61` bit
  0x02) is put into the pending remove; Brave (`+0x2B`) below 10 sets bit 0x01 of `+0x1BE+39` and `+24` = 0x81 (I: the
  low-Brave result); returns 2 when any of these queued something, else 0.
- V: a KO'd unit (unless `+0x05` bit 0x04 or `+0x06` bits 0x09 are set): while its countdown `+0x07` is not 0 it counts
  it down and returns 0. At 0: an Undead unit gets up when bit 0 of the random dword is set (KO into the pending remove,
  HP = 1 + max HP x a 15-bit random / 32768, returns 2). Otherwise it returns 1 and queues a Crystal (`+0x1BE+29` = 0x40)
  when the random dword meets the mask 0x10, or 0x110 for a unit whose `+0x1EE` has bit 0x08, else a Chest
  (`+0x1BE+30` = 0x01). So 50 % Undead revival, 50 % Crystal, and 75 % Crystal for the units with that bit.
- V: `+0x1EE` bit 0x08 is set on every unit built from a party save record (UnitWork_CopySaveFields writes 11 or 8
  there), so the party's own units turn into a Crystal 75 % of the time and enemies and guests 50 %.
- V: the caller treats a result with bit 0 set as "consume the turn now" (`Battle_TurnEngine` returns `slot | 0x300`);
  a result of 2 lets the turn start with the effect queued.
- V (seen live 2026-12-03, a unit KO'd for a test with its countdown at 1): the countdown went 1 -> 0 at the unit's next
  turn start and the Crystal or Chest came at the turn start after that; while the unit also had Stop it gained no CT and
  the countdown stayed at 1.
- V (2026-12-26): the draw at 0x14030F9BC is made at every turn start before anything is asked, also inside a trial of the battle AI: neither Ai_SaveTrialUnits nor Ai_RestoreTrialUnits touches the generator, so what the AI tries out changes the draws that follow.

## Referenced by

- Called by: [Battle_TurnEngine](Battle_TurnEngine.md)
- Observed behaviours: [AKnockedOutUnitBecomesACrystalAChestOrGetsUp](../behaviors/AKnockedOutUnitBecomesACrystalAChestOrGetsUp.md), [AKoCountdownOf255](../behaviors/AKoCountdownOf255.md), [BattleForkDeterminism](../behaviors/BattleForkDeterminism.md), [ChickenBelowBraveTen](../behaviors/ChickenBelowBraveTen.md), [KoLeavesSomeStatusesOnTheUnit](../behaviors/KoLeavesSomeStatusesOnTheUnit.md), [ReraiseHpIsATenth](../behaviors/ReraiseHpIsATenth.md)

## Notes

The first argument (the CT remainder) is not read. The Undead roll and the crystal roll read different bits of the same
random dword. The status ids: `+0x61` 0x20 KO, 0x10 Undead, 0x02 Evading; `+0x63` 0x20 Reraise; `+0x65` 0x01 Doom.

## Open questions

? what `+0x06` bits 0x09 stand for (`+0x05` bit 0x04 is the protected-story-unit bit from the battle entry: see the UnitWorkRecord field +0x05); ? the `+0x1BE+24` value
0x81 of the low-Brave path.
