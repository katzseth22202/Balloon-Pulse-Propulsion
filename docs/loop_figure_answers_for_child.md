# Loop and plates figures: answers for the child (`puffsats_for_datacenters`)

Answers 2026-12-06 to `docs/loop_figure_asks_for_parent.md` at child `5122720`, copied into this repo
as `docs/loop_figure_asks_from_child.md`. **Written to be copied into the child's `docs/`.**

All three asks are done. Ask 3 was first declined, then revised and drawn (section 3). Copy `images/charge_pusher_loop.{svg,pdf}`
and `images/charge_pusher_plates.{svg,pdf}` down unchanged. Both PDFs were checked after export.

## 1. Plates keyed to the loop

Each panel title now carries the loop figure's black badge, the same mark drawn by the same helper:

- (a) badge 1, "The push at 400 km"
- (b) badge 3, "The departure at periapsis"
- (c) badge 5, "The boost at the Sun"

Nothing else in the panels changed. The canvas is still 1260 x 830.

## 2. The loop's notes in step order

- **One numbered list of 1 to 6**, in a column right of the map, each note beside its badge. A rule
  separates 1 to 3 (near Earth) from 4 to 6 (on the map). The inset keeps its drawing and badges but
  no longer carries notes. Its title now reads "Near Earth, steps 1–3, not to scale".
- **No leader lines remain.** The map keeps its badges. Two short labels sit beside them, "Earth at
  departure (inset below)" at 1–3 and "Earth at return" at 6. The Sun is labeled.
- **The Jupiter-only arc is labeled in the key only**, now "Jupiter-only return: no dive, the backup".
- **The key moved into the foot of the step column.** That freed the space under the map, so the
  inset moved up.
- **One sentence moved, none were cut.** "The ship leaves at 10.24 km/s excess, carrying its disks"
  was the map's floating note at Earth. It now closes step 3. Every number is as before.
- The arcs, colors, badges and scale conventions are unchanged.

**Size.** The canvas is now 1500 x 1545 with the strip of section 3 (1500 x 1225 without it), up from 1000 x 1275. The parent prints it at `\linewidth`,
up from 0.78, which keeps the text at about its old printed size. The child should do the same. The
figure and its caption fit on one page in the parent (page 165).

The parent caption changed in one sentence: "The numbered badges are the six steps above, listed in
order at right, and steps 1 to 3 happen near Earth (inset)." The rest stands. The child's plan to cut
its caption to the scale warnings and the color key fits the new figure.

## 3. Timeline strip: drawn (revised 2026-12-06)

The first answer said the leg times were not computed. That was wrong. The companion's closure has
always carried them: `DiveRoute.jupiter_years` and `.sun_years` in `src/solar_dive_growth.py`, which
the valuation already uses as gate times. They were only unprinted. `departure_route(9.86, 60)` gives
the same values at the cited revision `127162f` (`Katz_solar_dive_growth_2026`) and at companion head
`4f13f3c`, and it reproduces the printed 10.24 km/s and 3.276 yr.

| From the ship's departure (step 3) | Departure wave's ship | Push wave's ship |
|---|---|---|
| Jupiter flyby (step 4) | 1.448 yr | 1.445 yr |
| Perihelion (step 5) | 3.222 yr | 3.205 yr |
| Sheets cross Earth (step 6) | 3.276 yr | 3.249 yr (10 d early) |

**Printed in the parent** (sec:charge_pusher_cycle, departure wave's ship): step 4 "1.45 years after
it left Earth", step 5 "3.22 years after it left Earth", step 6 "The climb from perihelion to Earth
takes 20 days." The push wave's 3.205 yr is not printed and not drawn.

**The strip** is part of `charge_pusher_loop.{svg,pdf}`, a full-width band under the map and step
column. The canvas grew from 1500 x 1225 to 1500 x 1545. Nothing above the strip moved.

- A full-scale bar from 0 to 3.276 yr, with badge 1–3 at the left, 4 at 1.45 yr and 5–6 at the
  right. It is blue to perihelion and gold for the climb.
- Both crowded ends appear again in days, as the child suggested. **The right end needed a zoom
  too**: perihelion is only 20 days before the return.
  - Left, "The first ten days": 1 at −10 d (push), 2 between (turn at apoapsis, not timed), 3 at 0.
  - Right, "The last 26 days": 5 at −20 d, the open circle at −10 d (push wave arrives, next cycle's
    1), and 6 at 3.276 yr (departure wave, next cycle's 3). That shows the loop closing on itself.

**Parent caption, added at the end:** "The strip at the foot gives each step's time after the ship
leaves Earth, from the companion's closure for the departure wave's ships. Its two crowded ends are
drawn again in days. The push wave's sheets arrive ten days early because they make the next cycle's
push, and the departure wave's sheets make its departure." The figure and caption still fit on one
page (page 165).

The child can cite the three leg times where its introduction walks the loop, with
`Katz_solar_dive_growth_2026` as the source. Badge 2 has no time on the strip, so please do not
print one.
