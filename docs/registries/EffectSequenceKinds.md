# EffectSequenceKinds

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [EffectSequence_Run](../functions/EffectSequence_Run.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 23 slots of tbl_EffectSequenceHandlers (0x140682F30): EffectSequence_Run calls the handler of an effect sequence entry's kind (entry byte +3) every frame. Six slots are an empty function; the others fly, flash, tint or spawn effect sprites.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="none"></a>0 | `none` |  | V | Empty function (returns at once). |
| <a id="projectileflight"></a>1 | `ProjectileFlight` |  | V | EffectSequence_ProjectileFlight: a model flown along the ground height to an end point. |
| <a id="hitflashsprites"></a>2 | `HitFlashSprites` |  | V | EffectSequence_HitFlashSprites: flashes the target's palette and spawns two sprite sets. |
| <a id="spawngroup16"></a>3 | `SpawnGroup16` |  | V | EffectSequence_SpawnGroup16: the sprites of effect sprite group 16. |
| <a id="screenflash"></a>4 | `ScreenFlash` |  | V | EffectFlash_Start: the screen flash tinted by an element colour. |
| <a id="holdtwoframes"></a>5 | `HoldTwoFrames` |  | V | EffectSequence_HoldTwoFrames: counts two frames and ends (queued after a kind 1 flight). |
| <a id="spawngroup10withcue"></a>6 | `SpawnGroup10WithCue` |  | V | EffectSequence_SpawnGroup10WithCue: effect sprite group 10 with a sound cue. |
| <a id="none_7"></a>7 | `none_7` |  | V | Empty function. |
| <a id="spawngroup6"></a>8 | `SpawnGroup6` |  | V | EffectSequence_SpawnGroup6: effect sprite group 6. |
| <a id="spawngroup7attile"></a>9 | `SpawnGroup7AtTile` |  | V | EffectSequence_SpawnGroup7AtTile: effect sprite group 7 on a tile. |
| <a id="none_10"></a>10 | `none_10` |  | V | Empty function. |
| <a id="none_11"></a>11 | `none_11` |  | V | Empty function. |
| <a id="spawngroup8withcue"></a>12 | `SpawnGroup8WithCue` |  | V | EffectSequence_SpawnGroup8WithCue: effect sprite group 8 with a sound cue. |
| <a id="spawngroup5rising"></a>13 | `SpawnGroup5Rising` |  | V | EffectSequence_SpawnGroup5Rising: effect sprite group 5, rising. |
| <a id="none_14"></a>14 | `none_14` |  | V | Empty function. |
| <a id="spawngroup4perunit"></a>15 | `SpawnGroup4PerUnit` |  | V | EffectSequence_SpawnGroup4PerUnit: up to two sprites of group 4 per unit. |
| <a id="none_16"></a>16 | `none_16` |  | V | Empty function. |
| <a id="spawngroup3cluster"></a>17 | `SpawnGroup3Cluster` |  | V | EffectSequence_SpawnGroup3Cluster: group 3 sprites into a shared pool. |
| <a id="palettestep"></a>18 | `PaletteStep` |  | V | EffectPalette_Step: a full-screen palette effect from six seed colours. |
| <a id="spawngroup15"></a>19 | `SpawnGroup15` |  | V | EffectSequence_SpawnGroup15: effect sprite group 15. |
| <a id="itemflight"></a>20 | `ItemFlight` |  | V | EffectSequence_ItemFlight: an item flown in a straight line, drawn as its icon or a model (I: Throw). |
| <a id="spawngroup11"></a>21 | `SpawnGroup11` |  | V | EffectSequence_SpawnGroup11: effect sprite group 11. |
| <a id="spawngroup14ring"></a>22 | `SpawnGroup14Ring` |  | V | EffectSequence_SpawnGroup14Ring: 30 sprites of group 14 moved in a ring. |

## Behavior

- V: the table is 23 pointers; the words after it are tbl_EffectKindRecords (4 bytes per effect kind), which kinds 1 and 20 read for the model they draw.

## Notes

A new kind needs code: the table holds function addresses.

## Open questions

? which effect kinds queue slots 3, 6, 8, 9, 12, 13, 19, 20 and 21.
