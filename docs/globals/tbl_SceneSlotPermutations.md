# tbl_SceneSlotPermutations

- **Kind:** global
- **Address:** `0x1406736B0`
- **Type:** `battle presentation / animation`

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

int32[24][4]: the 24 orders of a battle unit's four sprite layers (0 = the body, 1..3 = its other layers), by the unit's word +26 (sequence command 0xFF 0xE2 n sets it). SceneUnit_Draw walks a row from its first entry; the earlier entry is drawn on top (seen live 2026-12-02). Rows 0..5 start with the body, 6..11 have it second, 12..17 third, 18..23 last

## Referenced by

- Observed behaviours: [ABattleUnitDrawsFourSpriteLayersInItsOrderRow](../behaviors/ABattleUnitDrawsFourSpriteLayersInItsOrderRow.md)

## Open questions

None recorded.
