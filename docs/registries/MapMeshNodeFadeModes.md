# MapMeshNodeFadeModes

- **Kind:** registry
- **Area:** [Graphics](../areas/graphics.md)
- **Resolved by:** [MapMesh_NodeMode](../functions/MapMesh_NodeMode.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The values of the RefinedBgMeshNode fade_mode column (row +8) as the mesh stepping code uses them.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="show"></a>1 | `show` |  | V | State 1 with 1.0 (sub_1400D56A4); MapMesh_StepNodeFades sets the node visible at the end. |
| <a id="hide"></a>2 | `hide` |  | V | State 2 (sub_1400D56A4); MapMesh_StepNodeFades clears the node's visible bit. |
| <a id="hide_special"></a>3 | `hide_special` |  | V | Behaves like 2 in sub_1400D56A4 and MapMesh_StepNodeFades and is tested alone by sub_1400C9380, sub_1401F65E4 and sub_14025861C. |

## Behavior

- V: 0 (and a missing row) means no fade.

## Referenced by

- Observed behaviours: [MapIconsShowInTheViewFromAbove](../behaviors/MapIconsShowInTheViewFromAbove.md)

## Notes

The names of the three values are ours; what the states do on screen was not seen.

## Open questions

? the visual effect of each state.
