# TheWeaponSheetHoldsPicturesNoWeaponShows

- **Kind:** observed behaviour
- **Scope:** engine (battle sprites, the weapon a unit holds)
- **Area:** [Battle](../areas/battle.md)
- **Affects:** [EquipSprite_BuildPieces](../functions/EquipSprite_BuildPieces.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The held weapon sheet (g2d entry 161) has pictures no stock item draws: a boomerang, a round disc above it and two dolls in the top left corner.

## Behavior

- V (data, 2026-12-23): the boomerang covers x 166..204, y 246..284 of the 512 x 512 page, the 48 x 48 cell at (160, 240) (classic (80, 120), 24 x 24). It uses colours 1..4 and 15 of a weapon palette; with palette 3 it is wood brown.
- V (data, 2026-12-23): one frame of each held item file (406 of battle_wep1_shp.bin, 433 of battle_wep2_shp.bin) cuts the 24 x 24 cell at classic (80, 96), the disc; three strips further down the same frame would cut the boomerang. No stock sequence or strip does.
- V (seen live 2026-12-23): drawn as a held weapon with palette 3 the cell shows the whole boomerang.

## Notes

Our name.

## Open questions

? what the disc was meant for.
