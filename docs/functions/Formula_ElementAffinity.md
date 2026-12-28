# Formula_ElementAffinity

- **Address:** `0x140305554`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_ElementAffinity(uint8_t element)`
- **Callers:** Formula_104_WotLDistanceScaledPhysical, Formula_45_HolySword, Formula_46_DarkSwordCrush, Formula_EarthFloatAndAffinity, Formula_PhysAttackFull, sub_140309380
- **Callees:** Status_FilterPendingSets, Formula_ZeroResult

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

The target's element affinities applied to R+6: absorb, null, half, weak and the Oil double.

## Behavior

- V: with the element byte in cl: target +0x76 mask match sets R+18 bit 0x0400 (absorbed); +0x77 match calls Formula_ZeroResult (nullified); else +0x78 match halves R+6 and +0x79 match sets R+18 bit 0x0800 and doubles R+6.
- V: in the same non-null branch, element & target +0x63 bit 0x80 (status 16, Oil) sets R+36 bit 0x80 (I: the remove set, status 16 is Oil, so the doubled hit takes Oil away), doubles R+6 and sets R+39 = 8 when Status_FilterPendingSets(0) is non-zero.
- V: finally the element byte is stored at 0x1407B07BA.
- V (2026-12-28): how the masks combine follows from the order of the tests. Null wins over all: the absorb flag may be set already, but Formula_ZeroResult leaves R+2 = 5, for which Formula_FinalizeAbsorb does nothing. Half and weak on one element: halved, then doubled, so an odd damage loses 1. Absorb changes no amount here: the damage after the other masks becomes the heal, so weak and absorb heal twice the plain damage, half and absorb half of it.
- V (2026-12-28): this function is the only reader of a battle unit's masks +0x76..+0x79; +0x7A (strengthened) is read by Formula_ElemBoostWeapon and Formula_ElemBoostAction only (every byte read at these offsets in the executable was listed, functions without unwind data included).
- V: the Oil test ANDs the element byte with the target's status byte +0x63 and branches on the sign of the result, so only an element with bit 0x80 (Fire) meets Oil (bit 0x80 of +0x63).
- V: the halving is a signed word halved toward zero (movsx, cdq, sub, sar 1 at 0x140305591); each doubling adds the word to itself (16 bits, wrapping) at 0x1403055B1 and 0x1403055C8; the weakness and the Oil doubling stack (x 4).
- V (seen live 2026-11-30, Fire on a Black Goblin whose bytes were written between previews, the three factors raised to 300 / 100 / 100 percent): weak 50, halved 16, Oil 16 against 16 with no bit; the preview runs this step before the play mode's x 1.10.

## State touched

- Calls: [Status_FilterPendingSets](Status_FilterPendingSets.md), [Formula_ZeroResult](Formula_ZeroResult.md)

## Referenced by

- Called by: [Formula_99_SpeedTimesWeaponPower](Formula_99_SpeedTimesWeaponPower.md), [Formula_PhysAttackFull](Formula_PhysAttackFull.md)
- Resolves registries: [ElementBits](../registries/ElementBits.md)

## Notes

154 bytes, read whole. The absorb and weak flags are read later by Formula_FinalizeAbsorb and the result applier. Crosscheck: the store goes to 0x1407B07BA as the label dword_1407B07B8 plus 2 (named by label, not by address); +0x7A is named for its other two readers, this function does not read it.

## Open questions

None recorded.
