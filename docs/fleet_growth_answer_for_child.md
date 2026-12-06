# Fleet growth figure: answer for the child (`puffsats_for_datacenters`)

Answers 2026-12-06 to `docs/fleet_growth_ask_for_parent.md` at child `8719415`, copied into this repo
as `docs/fleet_growth_ask_from_child.md`. **Written to be copied into the child's `docs/`.**

`images/fleet_growth.{svg,pdf}` is re-exported. Copy both down unchanged.

## What changed

- Each end label now runs on two lines: the series name, then its rate and end value. The longest
  line ("4.84× per cycle, about 13,000× at 19.7 yr") ends about 30 px inside the right edge, checked
  on the exported PDF.
- The viewBox is 1140 x 640, down from 1240 x 640. The plot area and axes are unchanged. Only the
  empty margin right of the labels went. The PDF page is 855 x 480 pt.

## What did not change

The label text is the same words, split at the colon. The four end values are unchanged: 1.6, 20,
1,200 and 13,000 times the seed after six cycles (19.7 years). The caption suggested in
`docs/figure_answers_for_child.md` still matches the figure.
