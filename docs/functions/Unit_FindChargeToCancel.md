# Unit_FindChargeToCancel

- **Address:** `0x140271C50`
- **Area:** [Battle](../areas/battle.md)
- **Prototype:** `int Unit_FindChargeToCancel(uint8_t *unit, int cancel)`
- **Callers:** Battle_ApplyActionResult, sub_14020435C, sub_140271AC0
- **Callees:** Unit_SetChargeStateBits

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Finds the charge a hit unit (or the unit it is linked to) is preparing that a knockback breaks, and optionally cancels it.

## Behavior

- V: a unit qualifies when it is Readying (+0x61 bit 0x08), its charge counter +0x18D is not 0xFF and its request byte +0x1A1 is 8.
- V: when the unit does not qualify and its +0x1B4 has bit 0x40, it tries the linked unit (+0x1B4 & 0x1F); otherwise it returns 0.
- V: on a qualifying unit it calls Unit_SetChargeStateBits(unit, 0) when cancel is non-zero, and returns 1.
- V (in its caller, not in this body): Battle_ApplyActionResult calls it with cancel 0 when the result asks for a knockback (flag word +0x12 bit 0x4000); on 1 it sets result byte +0x22 bit 0x08 and the unit's +0x18D = 0xFF.

## State touched

- Calls: [Unit_SetChargeStateBits](Unit_SetChargeStateBits.md)

## Referenced by

- Observed behaviours: [BattleUnitMountLinkByte](../behaviors/BattleUnitMountLinkByte.md)

## Notes

Read whole in IDA (2026-11-30); was sub_140271C50. Result byte +0x22 is the first byte of the status-remove set (Readying = status 4, bit 0x08 of byte 0).

## Open questions

? what command byte 8 is (I: the command a knockback is allowed to break).
