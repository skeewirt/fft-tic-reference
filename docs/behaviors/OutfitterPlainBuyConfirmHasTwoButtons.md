# OutfitterPlainBuyConfirmHasTwoButtons

- **Kind:** observed behaviour
- **Scope:** Outfitter > Buy / Sell > confirm
- **Area:** [UI framework](../areas/ui-framework.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A purchase or sale chosen from the Outfitter's Buy or Sell list is confirmed with two buttons, Buy / Cancel or Sell / Cancel, the cursor on the first. The confirm layout (ffto_shop_confirm_ver02) also holds a 'Buy and Equip' label that stays hidden on this route; Optimal Fitting's confirm shows it.

## Behavior

- M: a Dagger bought and sold (2026-11-25) and an Oak Staff (2026-11-29, picture) showed only Buy / Cancel and Sell / Cancel.
- M: the 'Buy and Equip' text node is present in the layout's tree while the plain buy confirm is up, but not drawn.
- M: the gil changes by the confirm's total (16,065 - 100 = 15,965 on the buy, + 50 on the sale, 2026-11-25).

## Open questions

None recorded.
