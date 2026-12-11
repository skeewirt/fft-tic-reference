# OpeningCreditKinds

- **Kind:** registry
- **Area:** [UI framework](../areas/ui-framework.md)
- **Resolved by:** [OpeningCredit_Start](../functions/OpeningCredit_Start.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The kind values of the UIOpCredit rows (row +4) and the start routine OpeningCredit_Start calls for each.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="kind_1e"></a>30 | `kind_1E` |  | V | sub_1401C2814 (text line with horizontal and vertical offset). |
| <a id="kind_1f"></a>31 | `kind_1F` |  | V | sub_1401C14EC. |
| <a id="kind_20"></a>32 | `kind_20` |  | V | sub_1401C17FC. |
| <a id="kind_21"></a>33 | `kind_21` |  | V | sub_1401C1B4C. |
| <a id="kind_22"></a>34 | `kind_22` |  | V | sub_1401C1E60. |
| <a id="kind_23"></a>35 | `kind_23` |  | V | sub_1401C1214. |
| <a id="kind_25"></a>37 | `kind_25` |  | V | sub_1401C21B0. |
| <a id="kind_26"></a>38 | `kind_26` |  | V | sub_1401C24C4 (name block with left or right part). |

## Behavior

- V: every other kind takes the default case that only adds a fixed 54 to the y cursor.

## Notes

The routines were located from the switch; only sub_1401C2814 and sub_1401C24C4 were read in detail.

## Open questions

? what the other six routines draw.
