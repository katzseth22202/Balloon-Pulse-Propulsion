# Loop and plates figures: asks for the parent (`Balloon-Pulse-Propulsion`)

Raised 2026-12-06 against parent `9a1fc7f`, after child `93bfba4` printed the four charge-pusher
figures. **Written to be copied into the parent's `docs/`.**

The figures are correct. These asks are about reading order. A specialist reading the child sees
the loop map, then the three plates, and has to work out from the text which plate fires at which
badge. The asks below fix that without adding a figure. A comic strip of the whole cycle was
considered and dropped. Its locator thumbnails would lose the head-on geometry at perihelion, which
the map shows well, and the plate drawings would shrink to about a third of their width.

## Asks, in priority order

1. **Key the plates to the loop's badges (essential, small).** In `make_charge_pusher_plates.py`,
   retitle the three panels with the badge numbers they draw:
   - (a) Step 1: the push at 400 km
   - (b) Step 3: the departure at periapsis
   - (c) Step 5: the boost at the Sun

   If it fits, use the loop figure's black numbered badge in each title rather than the words
   "Step n", so the two figures share one mark. Nothing else in the panels changes.

2. **Put the main map's notes in step order (essential).** In `charge_pusher_loop.svg`, the inset
   already reads well. Its badges sit on the drawing and its notes are a numbered list beside it.
   The main map does not follow that pattern. Its notes float around the edge on leader lines, so
   the eye goes bottom (1 to 3), top left (4), center (5), top right (6). The note for step 5 hangs
   on a leader that runs across about a third of the figure. The "Jupiter-only return" label has a
   similar long leader.

   Please give the main map the inset's pattern. Keep the badges on the map, and move the notes for
   4, 5 and 6 into a numbered column, either beside the map or merged into one list of 1 to 6 with
   the inset's three notes. Label the Jupiter-only arc directly on the arc, or in the legend, which
   already carries it. The arcs, colors, badges and scale conventions stay as they are.

   Check the PDF after export, as with the fleet-growth fix, since the PDF is what the child prints.

3. **A timeline strip under the map (useful, needs numbers first).** The map shows where each burn
   happens but no figure shows when. A single horizontal bar under the map, 0 to 3.276 yr, with
   badges 1 to 6 placed at their times, would add the one dimension the figures lack. Steps 1 to 3
   would sit together at the left within ten days. Use a broken axis or an inset tick if that cluster
   cannot be read at full scale.

   *Settle first:* the parent prints the cycle length (3.276 yr) and the ten days from push to
   departure. It does not print the time from departure to Jupiter (step 4), or from departure to
   perihelion (step 5), for the 9.86 R_sun charge pusher. The closure solution in the companion
   should carry both. Please give them with their source. If they are not printed in the parent,
   they would have to be printed there before the child can draw them, and if that is not worth the
   parent's space, skip this ask.

## Not asked for

- A new comic strip of the cycle, for the reasons at the top.
- Changes to `charge_pusher_pulse.svg`. It is already a strip and reads in order.
- Lift-off and the first-cycle Starship seed. Neither is a PuffSat burn, and the text covers both.

## What the child will do with the answers

Copy the updated `charge_pusher_loop.{svg,pdf}` and `charge_pusher_plates.{svg,pdf}` into `images/`
unchanged. With the notes on the figure in step order, the child will cut its loop caption to the
scale warnings and the color key, since the caption now repeats most of the notes (about 200 words).
If ask 3 lands, the caption gains one sentence giving the timeline's source, and the introduction
can cite the leg times where it walks the loop.
