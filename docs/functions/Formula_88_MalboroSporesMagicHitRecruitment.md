# Formula_88_MalboroSporesMagicHitRecruitment

- **Address:** `0x1403090F4`
- **Area:** [Battle formulas](../areas/formulas.md)
- **Prototype:** `void Formula_88(void)`
- **Callers:** Formula dispatcher (`Formula_106_ReDispatchChainFormula`)
- **Callees:** shared formula pipeline (see [Battle formulas](../areas/formulas.md))
- **Dispatch ID:** 88

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Purpose

Malboro Spores: a chance from MA and X; a target that qualifies is turned into a malboro.

## Behavior

- V: Current-build decompilation confirms the chain and arithmetic shown above.
- V: Current-build symbol size is 149 bytes.
- V: Typical abilities: Malboro Spores.
- V: The earlier sheet validated the caster; the current code validates the target.
- V: the target must be a male, female or monster unit (+0x00 = 0x80..0x82), not of the malboro family (job +0x03 not 130..132), neither riding nor ridden (+0x1B4 = 0), and without the protected bit (+0x05 bit 0x04); any other gets no effect.
- V: what flag 2 does: Battle_ApplyActionResult clears every status of the unit; when the hit is shown sub_14026A7B8 sets bit 0x100 in the scene object's dword +352, and SceneUnit_RunRebuild then turns the unit into job 130 (Malboro) in place (Battle_RebuildUnitInPlace).

## Calculation

```text
Magic hit check (MA + X chain)
Then validate the target (team, redirect, unit id/type)
On valid: result flags (R+18) = 2: the target becomes a malboro
```

## Referenced by

- Observed behaviours: [CharacterByteRangesAndTheirReaders](../behaviors/CharacterByteRangesAndTheirReaders.md)

## Notes

Address and size are current-build values from `symbols/functions.json`. The calculation was verified by decompiling the current function; the earlier formula research was used only as a starting point.

## Open questions

None recorded.
