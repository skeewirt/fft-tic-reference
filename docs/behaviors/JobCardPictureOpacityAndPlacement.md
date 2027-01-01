# JobCardPictureOpacityAndPlacement

- **Kind:** observed behaviour
- **Scope:** engine (job card pictures)
- **Area:** [Graphics](../areas/graphics.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

A job card (the painting behind the Status panel) is a 400 x 652 picture that carries its own fade (one mask, the same on every card) and a blur that grows toward its lower left; its figure touches the top edge with the head left of the middle.

## Behavior

- V (data): the 38 stock cards are ui/ffto/icon/job_visual/texture/jv_NN_<m|f>_uitx, 400 x 652 with an alpha channel.
- M (2027-01-01, the 38 cards): one opacity mask lies over every card. A mask learnt from 19 of them gives the other 19 with a median error of 1 of 255 (mean 1.7; inside the figures). With t = y - 0.935 x and u = (456 - t) / 440 held to 0..1 it is 178.5 (0.4 u^1.25 + 0.6 (3 u^2 - 2 u^3)): 70 % of 255 up to t = 16, 0 from t = 456. The stored values of the full part are 178 to 182. Eight cards have up to 1,700 pixels above 186 (at most 227).
- M (2027-01-01): on top of it the edges are softened: top 0.89 in the first rows, 1 from row 12; right 0.93 in the last column, 1 from the tenth; bottom 1 down to about row 620, 0.89 at 632, 0.54 at 644, 0.2 at 650 (up to 75 pixels a row); left about 0.02 at column 0, 0.57 at 12, 0.87 at 21, 1 from 33 (two cards reach it with a solid shape: the sword of jv_03_m and the staff of jv_06_f).
- M (2027-01-01, 12 cards compared with sharp prints of the same paintings): the picture is sharp up to t = 80 and blurred behind it; the Gaussian that fits best has a sigma of 0.5 pixels at t 80 to 160, 1 at 180, 2 at 220, 4 at 260, 5 at 300, 6 from 340 on.
- V (seen live 2027-01-01): the Status panel shows the card's upper left part, about 360 x 495 of its pixels.
- M (the 38 cards): the figure starts in row 0 on every card; its rows 20..70 are 136 px wide in the median (quartiles 127 .. 170) and centred on x 188 (179 .. 194); its rows 150..330 span x 58 .. 316 in the median.

## Open questions

? whether the game adds a fade of its own when it draws the card.
