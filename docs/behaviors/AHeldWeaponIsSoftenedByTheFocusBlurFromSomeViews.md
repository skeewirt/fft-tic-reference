# AHeldWeaponIsSoftenedByTheFocusBlurFromSomeViews

- **Kind:** observed behaviour
- **Scope:** engine (battle drawing, the weapon a unit holds)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [sub_140260CF0](../functions/sub_140260CF0.md), [CharaRenderer_DofCocAndCompositePass](../functions/CharaRenderer_DofCocAndCompositePass.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

From some camera angles a weapon in a unit's hand is drawn soft, as if faded, while the unit stays sharp: any weapon, a stock sword too.

## Behavior

- V (seen live 2026-12-23, single frames of the window): a Squire on one tile, sky behind him, attacking the same way: with camera yaw 0xA00 a Broadsword in his hand has blurred edges, with yaw 0xE00 the same sword is sharp; a second weapon picture behaved the same at both angles.
- V (seen live 2026-12-23): the weapon's draw records (material 15) are the same at both angles but for the corners, so the softness does not come from the record.
- V (seen live 2026-12-23): a flying item drawn by sub_140311CB0 (corners as world positions) stayed sharp in front of the same sky.
- I: the depth of field pass blurs the weapon with the far background behind it.

## Notes

Our name.

## Open questions

? which depth the weapon's picture writes, and why the angle matters.
