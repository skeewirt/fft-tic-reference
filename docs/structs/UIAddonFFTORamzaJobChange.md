# UIAddonFFTORamzaJobChange

- **Kind:** structure
- **Area:** [UI framework](../areas/ui-framework.md)
- **Size:** 136 bytes

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The in-battle job change addon (vtable 0x140710E28, layout ffto_ramza_jobchange.uib): two sprite slots and two 'Unit' parts, one per figure.

## Fields

| Offset | Field | Type | Conf | Meaning |
|---|---|---|---|---|
| <a id="slot_before"></a>`0x30` | slot_before | `int32` | V | The drawing slot of the 'JobBefore' figure (-1 = none; bytes +76 / +77 = -1 at creation). |
| <a id="slot_after"></a>`0x50` | slot_after | `int32` | V | The drawing slot of the 'JobAfter' figure (bytes +108 / +109 = -1 at creation). |
| <a id="root_node"></a>`0x70` | root_node | `void *` | V | The root node. |
| <a id="part_before"></a>`0x78` | part_before | `void *` | V | The 'Unit' part of 'JobBefore' (the figure's sprite is registered on it). |
| <a id="part_after"></a>`0x80` | part_after | `void *` | V | The 'Unit' part of 'JobAfter'. |

## Behavior

- V: UIAddonRamzaJobChange_Create builds it, _BindNodes fills +120 / +128, _SetUnits builds the two sprite records (182 for the before figure, 183 for the after figure).

## Notes

Offsets are decimal; the other fields come from the addon base class.

## Open questions

None recorded.
