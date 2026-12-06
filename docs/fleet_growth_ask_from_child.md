# Fleet growth figure: ask for the parent (`Balloon-Pulse-Propulsion`)

Raised 2026-12-06 against parent `c2b384b`, after child `af4680a` copied down three of the four
charge-pusher figures from `docs/figure_answers_for_child.md`. **Written to be copied into the
parent's `docs/`.**

## The ask

`images/fleet_growth.pdf` clips its right-hand labels. The label at x = 788 in the 1240-wide
viewBox, "Sun dive, 9.86 R⊙: 3.24× per cycle, about 1,200× at 19.7 yr", runs past the page edge,
and its final "yr" is cut off. The 4 R⊙ label on the same column nearly touches the edge.

Please widen the viewBox, or wrap or shorten the four end labels, in `make_fleet_growth.py`, then
re-export the SVG and PDF. Check the PDF itself rather than the SVG, since the clip shows only after
export.

If the label text changes, say so, because the child's caption quotes the four end values (1.6, 20,
1,200 and 13,000 times the seed after six cycles).

## What the child will do with the answer

Copy `fleet_growth.{svg,pdf}` into `images/` unchanged and print it beside `tab:no_sun_loop` in
`sec:no_sun_loop`, with the caption the parent suggested in `docs/figure_answers_for_child.md`.
Nothing else in the child waits on this figure.
